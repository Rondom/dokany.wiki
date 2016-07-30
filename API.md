# Dokan API
## API Wrapping
The following C/C++ API described on this page was wrapped in several languages so you don't have to do it again if developing in a high level language. See the list bellow:
 * [DotNet](https://github.com/dokan-dev/dokan-dotnet)
 * [Go](https://godoc.org/github.com/keybase/kbfs/dokan)
 * [Python](https://github.com/PyFilesystem/pyfilesystem)
 * [FUSE](FUSE)
 * [Java](https://github.com/dokan-dev/dokan-java)
 * [Delphi](https://github.com/dokan-dev/dokan-delphi)
 * [Ruby](https://github.com/dokan-dev/dokan-ruby)

## How to create your file systems
To create a file system, an application needs to implement functions in
DOKAN_OPERATIONS structure (declared in dokan.h). Once implemented,
you can invoke DokanMain function with DOKAN_OPERATIONS as parameter
in order to mount the file system. The semantics of functions in
DOKAN_OPERATIONS are similar to corresponding Windows APIs with the same
name. The parameters for these functions are therefore the same as for
their counterpart Windows APIs. These functions are called from many
threads so they need to be thread-safe, otherwise many problems may
occur.

These functions are typically invoked in this sequence:

1. CreateFile (or OpenDirectory, CreateDirectory)
2. Other functions
3. Cleanup
4. CloseFile

Before file access operations (listing directory entries, reading file
attributes, ...), file creation functions (OpenDirectory, CreateFile,
...) are always invoked. On other hand, the function Cleanup always
gets called by the Dokan file system driver when the file is closed by
the CloseHandle Windows API.  Each function should return STATUS_SUCCESS when the
operation succeeds, otherwise it should return NtStatus
that represents Win32 error code (See [Mapping NT Status Error Codes to Win32 Error Codes]( https://support.microsoft.com/en-us/kb/113996)). For example, when CreateFile can't open a file (Win32 error ERROR_FILE_NOT_FOUND), you
should return STATUS_OBJECT_NAME_NOT_FOUND.

The last parameter of each function is a DOKAN_FILE_INFO structure :

```C
typedef struct _DOKAN_FILE_INFO {
  ULONG64 Context;             // FileSystem can store anything here
  ULONG64 DokanContext;        // Used internally, never modify
  PDOKAN_OPTIONS DokanOptions; // A pointer to DOKAN_OPTIONS
                               // which was passed to DokanMain.
  ULONG ProcessId;     // process id for the thread that originally requested a
                       // given I/O operation
  UCHAR IsDirectory;   // requesting a directory file
  UCHAR DeleteOnClose; // Delete on when "cleanup" is called
  UCHAR PagingIo;      // Read or write is paging IO.
  UCHAR SynchronousIo; // Read or write is synchronous IO.
  UCHAR Nocache;
  UCHAR WriteToEndOfFile; //  If true, write to the current end of file instead
                          //  of Offset parameter.

} DOKAN_FILE_INFO, *PDOKAN_FILE_INFO;
```

Each file handle from user mode is associated with a DOKAN_FILE_INFO
struct. Hence, the content of the struct does not change if the same
file handle is used. The struct is created when the file is opened by
CreateFile system call and destroyed when the file is closed by
CloseHandle system call. The meaning of each field in the struct is as
follows:

  * Context : Arbitrary value assigned by the file system
  application. File system application can freely use this variable to
  store values that are constant in a file access session (the period
  from CreateFile to CloseFile) such as file handle, etc.

  * DokanContext : Reserved. Used internally by Dokan library. Never modify.
  * ProcessId : Process ID of the process that opened the file.
  * IsDirectory : Determines if the opened file is a directory, see
  exceptions below. File system is responsible for it.

```C
   int (*CreateFile) (
       LPCWSTR,      // FileName
       DWORD,        // DesiredAccess
       DWORD,        // ShareMode
       DWORD,        // CreationDisposition
       DWORD,        // FlagsAndAttributes
       PDOKAN_FILE_INFO);

   int (*OpenDirectory) (
       LPCWSTR,          // FileName
       PDOKAN_FILE_INFO);

   int (*CreateDirectory) (
       LPCWSTR,          // FileName
       PDOKAN_FILE_INFO);
```

When the variable IsDirectory is set to TRUE, the file under the
operation is a directory. When it is FALSE, the file system
application programmers are required to set the variable to TRUE if
the current operation acts on a directory. If the value is FALSE and
the current operation is not acting on a directory, the programmers
should not change the variable. Note that setting the variable to TRUE
when a directory is accessed is very important for the Dokan
library. If it is not set correctly, the library does not know the
operation is acting on a directory and many problems may occur.
CreateFile should call `SetLastError(ERROR_ALREADY_EXISTS);` when the
CreationDisposition is CREATE_ALWAYS or OPEN_ALWAYS and the file requested already existed. 

```C
   int (*Cleanup) (
       LPCWSTR,      // FileName
       PDOKAN_FILE_INFO);

   int (*CloseFile) (
       LPCWSTR,      // FileName
       PDOKAN_FILE_INFO);
```

Cleanup is invoked when the function CloseHandle in Windows API is
executed. If the file system application stored a file handle in the
Context variable when the function CreateFile is invoked, this should
be closed in the Cleanup function, not in CloseFile function. If the
user application calls CloseHandle and subsequently opens the same
file, the CloseFile function of the file system application may not be
invoked before the CreateFile API is called. This may cause a sharing
violation error.  Note: when applications make use of memory mapped
files, WriteFile or ReadFile functions may be invoked after Cleanup in
order to complete the I/O operations. The file system application
should also properly work in this case.

```C
   int (*FindFiles) (
       LPCWSTR,           // PathName
       PFillFindData,     // call this function with PWIN32_FIND_DATAW
       PDOKAN_FILE_INFO); //  (see PFillFindData definition)

   // You should implement either FindFiles or FindFilesWithPattern
   int (*FindFilesWithPattern) (
       LPCWSTR,           // PathName
       LPCWSTR,           // SearchPattern
       PFillFindData,     // call this function with PWIN32_FIND_DATAW
       PDOKAN_FILE_INFO);
```

FindFiles or FindFilesWithPattern are called in order to respond to
directory listing requests. You should implement either FindFiles or
FindFilesWithPattern.  For each directory entry, file system
applications should call the function FillFindData (passed as a
function pointer to FindFiles, FindFilesWithPattern) with the
WIN32_FIND_DATAW structure filled with directory information:
FillFindData( &win32FindDataw, DokanFileInfo ).  It is the
responsibility of file systems to process wildcard patterns because
shells in Windows are not designed to work properly with pattern
matching. When file system application provides FindFiles, the
wildcard patterns are automatically processed by the Dokan
library. You can control wildcard matching by implementing
FindFilesWithPattern function.  The function DokanIsNameInExpression
exported by the Dokan library (dokan.dll) can be used to process
wildcard matching.

## Mounting
```C
   #define DOKAN_OPTION_DEBUG 1         // ouput debug message
   #define DOKAN_OPTION_STDERR 2        // ouput debug message to stderr
   #define DOKAN_OPTION_ALT_STREAM 4    // use alternate stream
   #define DOKAN_OPTION_WRITE_PROTECT 8 // mount drive as write-protected.
   #define DOKAN_OPTION_NETWORK 16	// use network drive, you need to
                                        // install Dokan network provider.
   #define DOKAN_OPTION_REMOVABLE 32    // use removable drive
   #define DOKAN_OPTION_MOUNT_MANAGER 64 // use mount manager
   #define DOKAN_OPTION_CURRENT_SESSION 128 // mount the drive on current session only
   #define DOKAN_OPTION_FILELOCK_USER_MODE 256 // FileLock in User Mode

   typedef struct _DOKAN_OPTIONS {
       USHORT  Version;  // Supported Dokan Version, ex. "530" (Dokan ver 0.5.3)
       ULONG   ThreadCount;  // number of threads to be used
       ULONG   Options;  // combination of DOKAN_OPTIONS_*
       ULONG64 GlobalContext;  // FileSystem can use this variable
       LPCWSTR MountPoint;  // mount point "M:\" (drive letter) or
                            // "C:\mount\dokan" (path in NTFS)
       LPCWSTR UNCName;    // UNC provider name
       ULONG Timeout;      // IrpTimeout in milliseconds
       ULONG AllocationUnitSize; // Device allocation size
       ULONG SectorSize;         // Device sector size
   } DOKAN_OPTIONS, *PDOKAN_OPTIONS;

   int DOKANAPI DokanMain(
       PDOKAN_OPTIONS    DokanOptions,
       PDOKAN_OPERATIONS DokanOperations);
```

As stated above, the file system can be mounted by invoking DokanMain
function. The function blocks until the file system is unmounted. File
system applications should fill DokanOptions with options for Dokan
runtime library and DokanOperations with function pointers for file
system operations (such as CreateFile, ReadFile, CloseFile, ...)
before passing these parameters to DokanMain function.  Functions in
DokanOperations structure need to be thread-safe, because they are
called in several threads (not the thread invoking DokanMain) with
different execution contexts.

Dokan options are as follows:

 * Version:
    The version of Dokan library. You have to set a supported version.
    Dokan library may change the behavior based on this version number.
    ie. 530 (Dokan 0.5.3)
 * ThreadCount:
    The number of threads internally used by the Dokan library.
    If this value is set to 0, default value will be used.
    When debugging the file system, file system application should
    set this value to 1 to avoid nondeterministic behaviors of
    multithreading.
 * Options :
    A bitwise-or combination of DOKAN_OPTION_* constants.
 * GlobalContext:
    Your filesystem can use this variable to store a mount specific
    structure.
 * MountPoint:
    A mount point. Either a "M:\" drive letter or a "C:\mount\dokan" directory
    (needs to be empty) in NTFS.
 * UNCName:
    UNC Name for the [Network Redirector](https://msdn.microsoft.com/en-us/library/windows/hardware/ff556761(v=vs.85).aspx)

## Unmounting
File system can be unmounted by calling the function DokanUnmount or
DokanRemoveMountPoint.  In most cases when the programs or shells using
the file system hang, unmount operation will solve the problem by
bringing the system to a previous state when the file system was not
mounted.

User may use command line to unmount file system like this:
   > dokanctl.exe /u DriveLetter

## Network Provider
If mounting is done with DOKAN_OPTION_NETWORK, you need Dokan Network Provider for it to work correctly.
This file *must* be copied to `%WINDIR%\system32` and you can register the provider on your system with `dokanctl.exe /i n` command.

Without this [Network Provider](https://msdn.microsoft.com/en-us/library/windows/desktop/aa378776%28v=vs.85%29.aspx), Windows Explorer will not handle well Virtual drives mounted as network share and your drive could appears disconnected.

If Network Redirector is setup by setting up an UNC Name, Dokan Network Provider will assign UNC Name to the drive label automatically.

## Testing your FileSystem
You can test you filesystem by using different tools.
Microsoft has his own tools like [Runkarr](https://msdn.microsoft.com/en-us/library/windows/hardware/hh998457%28v=vs.85%29.aspx), [ IFSTest](https://msdn.microsoft.com/en-us/library/gg607473%28v=vs.85%29.aspx) or [Device Fundamentals](https://msdn.microsoft.com/windows/hardware/drivers/develop/how-to-select-and-configure-the-device-fundamental-tests).

There is also [WinFSTest](https://github.com/Liryna/winfstest), Dokany is automatically running it on the sample mirror at every commit with appveyor.

For C# developpers, there is [DokanNet.Tests](https://github.com/dokan-dev/dokan-dotnet/tree/master/DokanNet.Tests) made by @viciousviper that currently only test C# Mirror sample but can easily be changed to test a C# Dokan FS.

## Misc
If there are bugs in Dokan library or file system applications which
use the library, you will get the Windows blue screen. Therefore, it
is strongly recommended to use Virtual Machine when you develop file
system applications.