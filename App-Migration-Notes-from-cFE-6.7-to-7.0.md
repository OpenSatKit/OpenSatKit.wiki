# cFE Caelum (aka 7.0) App Developer Upgrade Notes

This page summarizes changes that need to be made to upgrade to cFE Caelum. Still needs some formating but I wanted to get the notes public frist then clean up.

I was upgrading from cFE 6.7.1 so I'm not sure whether a change is due to 7.0 or between 6.7.1 and 7.0. Thanks to Beth Timmons and Joe Hickey for their inputs and explanations.

## Uniform API design for return status and return values
* Functions return status and values that need to be returned are returned through an argument. These changes impact local variable declarations and often impact error case event message parameters.

## Refactored cFE directory structure and API header file exposure
* .../cfe/modules/core_api/fsw/inc

## Stricter compiler settings
* Werror=discarded-qualifiers 
* Werror=unused-but-set-variable
* Werror=cast-align

## cFE: cfe_error.h (OSAPI status codes)

sed -i 's/CFE_OS_ERROR/OS_ERROR/g' *.c

sed -i 's/OS_FS_ERROR/OS_ERROR/g' *.c

sed -i 's/OS_FS_SUCCESS/OS_SUCCESS/g' *.c

## Replace boolean with C language bool 

sed -i 's/TRUE/true/g' *.c

sed -i 's/FALSE/false/g' *.c

sed -i 's/boolean/bool   /g' *.c

sed -i 's/boolean/bool   /g' *.h

or

sed -i 's/boolean/bool/g' *.c

sed -i 's/boolean/bool/g' *.h

## EVS: Replace event message types

sed -i 's/CFE_EVS_ERROR/CFE_EVS_EventType_ERROR/g' *.c

sed -i 's/CFE_EVS_INFORMATION/CFE_EVS_EventType_INFORMATION/g' *.c

sed -i 's/CFE_EVS_DEBUG/CFE_EVS_EventType_DEBUG/g' *.c

sed -i 's/CFE_EVS_CRITICAL/CFE_EVS_EventType_CRITICAL/g' *.c

## ES: Replace depcrecated macros

sed -i 's/CFE_ES_APP_RUN/CFE_ES_RunStatus_APP_RUN/g' *.c

sed -i 's/CFE_ES_APP_ERROR/CFE_ES_RunStatus_APP_ERROR/g' *.c

sed -i 's/CFE_ES_DEFAULT_CRC/CFE_MISSION_ES_DEFAULT_CRC/g' *.c

sed -i 's/CFE_ES_DEFAULT_CRC/CFE_MISSION_ES_DEFAULT_CRC/g' *.h

## ES: CFE_ES_RegisterApp() Deprecated
* Remove *CFE_ES_RegisterApp()* often impacts logic based on return status 

## ES: CFE_ES_RegisterChildTask() Deprecated
- Remove *CFE_ES_RegisterChildTask()*

## SB: New Buffer and Message Design
* *Buffer* and *Message* distinction.  A *Buffer* refers to the generic piece of data that is moved on the Software Bus.  By enforcing alignment at the level of the software bus buffers, unnecessary padding/alignment of local messages is avoided, and the software bus buffer can be cast to any local message type.  A *Message* can be thought of as a specific case of a *Buffer*.  In general, an application will receive a buffer from the Software Bus, cast that buffer to a message type, and then process the specific message.  For message processing, a new message module was added to abstract the header format from software bus operations.  All the accesses to the header info (typically just MsgId, size, type) from the software bus now utilize APIs, such that different message formats can be supported (via alternate message module implementations) without any impact to SB.
* Introduction of a message module, *CFE_MSG_*
* New APIs for manipulating messages and buffers 
* Strict alignment enforcement adn type-based headers

**Updating Telemetry Packets & Management**
* Redefine header: uint8 TlmHeader[CFE_SB_TLM_HDR_SIZE] => CFE_MSG_TelemetryHeader_t TlmHeader
* Remove OS_PACK
* Change init use type-based init message: CFE_MSG_Init(~HkPkt.TlmHeader.Msg, ~HK_TLM_MID, ~TLM_HK_LEN);
* Time stamp and send telemetry

   CFE_SB_TimeStampMsg(&(~HkPkt.TlmHeader.Msg));

   CFE_SB_TransmitMsg(&(~HkPkt.TlmHeader.Msg), true);


**Updating Command Packets**
* Redefine header: uint8 CmdHeader[CFE_SB_CMD_HDR_SIZE] => CFE_MSG_CommandHeader_t CmdHeader
   
**Subscribing to & Processing Messages**
* CFE_SB_Subscribe(CFE_SB_ValueToMsgId(~_CMD_MID), ~.CmdPipe);
* Data is now received from the Software Bus as a bufferand use message interface to access header info
   CFE_SB_RcvMsg => CFE_SB_ReceiveBuffer

   CFE_SB_InitMsg => CFE_MSG_Init

   CFE_SB_GetMsgId => CFE_MSG_GetMsgId

   CFE_SB_GetCmdCode => CFE_MSG_GetFcnCode

   CFE_SB_GetTotalMsgLength => CFE_MSG_GetSize

* For example:

   int32             Status;

   CFE_SB_Buffer_t*  SbBufPtr;

   CFE_SB_MsgId_t    MsgId;

   CFE_MSG_FcnCode_t FuncCode;

   Status = CFE_SB_ReceiveBuffer(&SbBufPtr, KitCi.CmdPipe, CFE_SB_POLL);

   CFE_MSG_GetMsgId(&SBBufPtr->Msg, &MsgId);

   switch (CFE_SB_MsgIdToValue(MsgId))


   CFE_MSG_GetFcnCode(&SbBufPtr->Msg, &FuncCode);

   CFE_MSG_ValidateChecksum(&SbBufPtr->Msg, &ChecksumValid);

   
* A message processing function needs to cast from a const SB buffer pointer to a const user message type
* Change all CFE_SB_MsgPtr_t to CFE_SB_Buffer_t

   bool CmdFunction(const CFE_SB_Buffer_t* SbBufPtr)

      const  UserMsg_t *UserMsg = (const UserMsg_t*) SbBufPtr;

## SB: Other Notes

* When sending data on the Software Bus, an application developer can choose to send a Message or a Buffer.  Sending a message is simpler, and the CFE_SB_TransmitMsg is almost a direct substitution for CFE_SB_SendMsg.

CFE_SB_SendMsg => CFE_SB_TransmitMsg

* However, when performing a zero-copy send, a Buffer is transmitted.  The CFE_SB_ZeroCopyGetPtr and CFE_SB_ZeroCopyReleasePtr API calls now use Buffers and a CFE_SB_TransmitBuffer API call will send the buffer:

CFE_SB_Buffer_t *CFE_SB_ZeroCopyGetPtr(size_t MsgSize,  CFE_SB_ZeroCopyHandle_t *BufferHandle);

CFE_Status_t CFE_SB_ZeroCopyReleasePtr(CFE_SB_Buffer_t *Ptr2Release, CFE_SB_ZeroCopyHandle_t ZeroCopyHandle);

CFE_Status_t CFE_SB_TransmitBuffer(CFE_SB_Buffer_t *BufPtr,

CFE_SB_ZeroCopyHandle_t ZeroCopyHandle, bool IncrementSequenceCount);

* So the "CFE_SB_TransmitBuffer" is part of what was previously the zero-copy SB API.  As part of the 7.0 changes we got rid of the extra "zero copy handle" thing, and simplified the APIs.
* When sending a message via SB you still have two basic choices, you can use your own buffer, fill it, and send it, and then also re-use that buffer on the next message (most "Send HK" stuff uses this pattern) or you can dynamically allocate a buffer from SB, fill it, and send it.  This is the zero copy method.  But in this method you cannot re-use the buffer, you need to get a new buffer for the next message.

* For the first method, you must use CFE_SB_TransmitMsg() to send your message - this gets a buffer from the pool and makes a copy internally, and sends the copy.
* For the second method, you use  CFE_SB_AllocateMessageBuffer() followed by CFE_SB_TransmitBuffer() to send your message - this just sends it in the buffer its already in.

* Note that for the SB "broadcast" to work, which uses reference counting and deferred buffer release, the memory that holds all messages that are "in-transit" must be from the SB buffer pool.  SB returns it to the pool only once all receivers have released it.  Hence why SB needs to have full control over this memory.  So either way you send a message, the memory must come from the SB pool.

* CFE_SB_GetUserDataLength return chnaged but parameters the same: size_t CFE_SB_GetUserDataLength(const CFE_MSG_Message_t *MsgPtr);

* CCSDS headermacros deprecated: e.g., CCSDS_RD_SEQ => CFE_MSG_GetSequenceCount

CFE_SB_GetTotalMsgLength

CFE_MSG_Size_t *Size;

CFE_MSG_GetSize((const CFE_MSG_Message_t *)NewEntry), &Size);

## Endian
* CFE_MAKE_BIG16 need to include new header #include "cfe_endian.h"

## OSAL: Socket API Overhaul
* #include "network_includes.h" =>  #include "osapi-sockets.h" 
* struct sockaddr_in => OS_SockAddr_t
* Look at [CI_LAB](https://github.com/nasa/ci_lab/) and [TO_LAB](https://github.com/nasa/to_lab/) for examples

## OSAL: OS_open() and OS_create() deprecated
* Replace *OS_open()* and *OS_creat()* with OS_OpenCreate()
* They have been combined into a single function, OS_OpenCreate
* Flags provided to *OS_OpenCreate()* distinguish between opening and creating
* The file handle and return status have been separated into two variables so it's more work than a substitution. FIle handle is a parameter and not a return value
* Code structure and status reporting will be impacted
* Example substitutions are below:

**Old Open Example**

int32 FileHandle;

FileHandle = OS_open(Filename, OS_READ_WRITE, 0)

**New**

int32      Status;

osal_id_t  FileHandle;

Status = OS_OpenCreate(&FileHandle, Filename, OS_FILE_FLAG_NONE, OS_READ_WRITE);

if (Status == OS_SUCCESS)

...

**Old Create Example**

int32 FileHandle;

FileHandle = OS_creat(Filename, OS_WRITE_ONLY);

**New:**

int32      Status;

osal_id_t  FileHandle;

Status = OS_OpenCreate(&FileHandle, Filename, OS_FILE_FLAG_CREATE | OS_FILE_FLAG_TRUNCATE, OS_READ_WRITE);

if (Status == OS_SUCCESS)

...

## OSAL: OS_opendir(), OS_readdir() Deprecated 
* See osapi-dir.h
* *OS_opendir()* => int32 OS_DirectoryOpen(osal_id_t *dir_id, const char *path)
* *OS_readdir()* => int32 OS_DirectoryRead(osal_id_t dir_id, os_dirent_t *dirent)
* *OS_closedir()* => int32 OS_DirectoryClose(osal_id_t dir_id)
* Note use of osal_id_t, see below

## OSAL: Object Identifer Design 
* TBD

## CFE_TIME_FS2CFESeconds() Deprecated
* *CFE_TIME_FS2CFESeconds()* => *int32 OS_GetLocalTime(OS_time_t *time_struct)*

## CFE_FS_Decompress() Deprecated
* *CFE_FS_Decompress()* => *CFE_PSP_Decompress*

## OS_fsBlocksFree() and OS_fsBytesFree() Deprecated 
* Replace with *int32 OS_FileSysStatVolume(const char *name, OS_statvfs_t *statbuf)* 