## Dokan FUSE
Dokan Fuse is a wrapper library that makes Dokan compatible with FUSE API.
Now available by default in main source repository and installers, Dokan Fuse comes from an original work of Alex Besogonov, fuse4win project.

To use it, you only have to link with the dynamic library *dokanfuse.dll*.

### TODO
 * Currently special entries '.' and '..' in walk_directory/walk_directory_getdir are not 
processed correctly. Particularly, they have incorrect timestamps. Fix this.
 * Try to emulate Unix permissions using Windows ACLs.
 * Fix symlink handling.

## FUSE / Dokan map
The table bellow describes the approximate mapping required if you attempt to port your FUSE application manually without Dokan Fuse.

| FUSE | Dokan |
|---|---|
| fuse_operations::mknod <br /> fuse_operations::create <br /> fuse_operations::open <br /> fuse_operations::mkdir <br /> fuse_operations::opendir | DOKAN_OPERATIONS::CreateFile <br /> DOKAN_OPERATIONS::OpenDirectory |
| fuse_operations::release <br /> fuse_operations::releasedir | DOKAN_OPERATIONS::Cleanup |
| fuse_operations::read | DOKAN_OPERATIONS::ReadFile |
| fuse_operations::write | DOKAN_OPERATIONS::WriteFile |
| fuse_operations::flush | DOKAN_OPERATIONS::FlushFileBuffers |
| fuse_operations::readdir | DOKAN_OPERATIONS::FindFiles |
| fuse_operations::utimens | DOKAN_OPERATIONS::SetFileAttributes |
| fuse_operations::getattr | DOKAN_OPERATIONS::GetFileInformation |
| fuse_operations::access | DOKAN_OPERATIONS::GetFileSecurity |
| fuse_operations::unlink | DOKAN_OPERATIONS::DeleteFile |
| fuse_operations::rmdir | DOKAN_OPERATIONS::DeleteDirectory |
| fuse_operations::rename | DOKAN_OPERATIONS::MoveFile |
| fuse_operations::truncate <br /> fuse_operations::ftruncate | DOKAN_OPERATIONS::SetEndOfFile |
| fuse_operations::lock | DOKAN_OPERATIONS::LockFile <br /> DOKAN_OPERATIONS::UnlockFile |
| fuse_operations::chmod <br /> fuse_operations::chown | DOKAN_OPERATIONS::SetFileSecurity |
| fuse_operations::statfs | DOKAN_OPERATIONS::GetDiskFreeSpace <br /> DOKAN_OPERATIONS::GetVolumeInformation |

## Important Note 
 * When using Dokan FUSE API, you need to explicitly change all references of *struct stat* to *struct FUSE_STAT* if you don't use cygwin/msys2 64bits to compile(not even mingw in msys2). Otherwise you get stack overflows(with symptoms like drive appears and disappears quickly or even BSOD) because *struct stat* doesn't match the one used by Dokan FUSE library. To be safe, just change it regardless of what toolchain you're using. *struct FUSE_STAT* is defined in *fuse_win.h*, which is already included by *fuse.h*.  

## Using FUSE in other languages
| Language | Project |
|---|---|
| Python | [fusepy](https://github.com/terencehonles/fusepy) |
| Javascript | [fuse-bindings](https://github.com/mafintosh/fuse-bindings), [fuse4js](https://github.com/bcle/fuse4js) |
| Java | [fuse-jna](https://github.com/EtiennePerot/fuse-jna), [jnr-fuse](https://github.com/SerCeMan/jnr-fuse) |
| Ruby | [rfusefs](https://github.com/lwoggardner/rfusefs) |
| .NET (C#, VB.NET ...) | [mono-fuse](https://github.com/jonpryor/mono-fuse) |