
DLL IoDeviceTracking some routines and throws exceptions to notify debugger with an option to modify the action or extract arguments. CreateFileA is promoted to Unicode in the DLL and is sent to the debugger in the same way as CreateFileW.


Routines talked about in this sectio.
1. CreateFileA - MSDN routine is [CreateFileA](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-createfilea)
2. CreateFileW - MSDN routine is [CreateFileW](https://learn.microsoft.com/en-us/windows/win32/api/fileapi/nf-fileapi-createfilew)


To check and extract data from this particular exception:  use the routines below. They are extensions of `DebugEventExceptionInfo ` which lets one read information about exception events received/contained within the `DebugEvent` structure.

* `IsIoDeviceTelemetryException() `- checks a hardcoded value that IoDeviceTracking throws exceptions under via RaiseException()
* `GetIoDeviceExceptionType() `- checks a hard coded location in the information gained from the exception that indicates this exception is for CreateFileA/W.
* `GetCreateFileSettings `- returns an instance of `IoDeviceTelemetryCreateFile`, which lets you exact argument settings and swap out the Last Error value and returned Handle.


`IoDeviceTelemetryCreateFile`  - This class lets you get the arguments passed and sub out the [Last Error value](https://learn.microsoft.com/en-us/windows/win32/api/errhandlingapi/nf-errhandlingapi-setlasterror) and the returned handle to one of your choice.


Putting this all together lets you attempt to track what CreateFile based resources the process attempts to access and possibly redirect to one of your choice. 