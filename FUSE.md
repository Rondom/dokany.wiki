## Dokan FUSE
Dokan Fuse is a wrapper library that makes Dokan compatible with FUSE API.
Now available by default on main source repository and installers, Dokan Fuse come from an original work of Alex Besogonov, fuse4win project.

To use it, you only have to link with the static library *dokanfuse.lib*.

### TODO
 * Currently special entries '.' and '..' in walk_directory/walk_directory_getdir are not 
processed correctly. Particularly, they have incorrect timestamps. Fix this.
 * Try to emulate Unix permissions using Windows ACLs.
 * Fix symlink handling.

## FUSE / Dokan map
The table bellow describe the approximate mapping required if you attempt to port your FUSE application manually without Dokan Fuse.

| FUSE | Dokan |
|---|---|
| fuse_operations::mknod <br /> fuse_operations::create <br /> fuse_operations::open <br /> fuse_operations::mkdir <br /> fuse_operations::opendir | DOKAN_OPERATIONS::CreateFile <br /> DOKAN_OPERATIONS::OpenDirectory |
| fuse_operations::release <br /> fuse_operations::releasedir | DOKAN_OPERATIONS::Cleanup |
| fuse_operations::read | DOKAN_OPERATIONS::ReadFile |
| fuse_operations::write | DOKAN_OPERATIONS::WriteFile |
| fuse_operations::flush | DOKAN_OPERATIONS::FlushFileBuffers |
| fuse_operations::readdir | DOKAN_OPERATIONS::FindFiles |
| fuse_operations::utimens | DOKAN_OPERATIONS::SetFileAttributes |
| fuse_operations::access | ~~DOKAN_OPERATIONS::GetFileSecurity~~ |
| fuse_operations::unlink | DOKAN_OPERATIONS::DeleteFile |
| fuse_operations::rmdir | DOKAN_OPERATIONS::DeleteDirectory |
| fuse_operations::rename | DOKAN_OPERATIONS::MoveFile |
| fuse_operations::truncate <br /> fuse_operations::ftruncate | DOKAN_OPERATIONS::SetEndOfFile |
| fuse_operations::lock | DOKAN_OPERATIONS::LockFile <br /> DOKAN_OPERATIONS::UnlockFile |
| fuse_operations::chmod <br /> fuse_operations::chown | ~~DOKAN_OPERATIONS::SetFileSecurity~~ |
| fuse_operations::statfs | DOKAN_OPERATIONS::GetDiskFreeSpace <br /> DOKAN_OPERATIONS::GetVolumeInformation |
