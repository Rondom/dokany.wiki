**To move your dokan legacy application (< 0.7.4) to Dokany >= 0.8.0:**
* Change win32 errors to NTSTATUS. (More info and help [here](https://github.com/dokan-dev/dokany/pull/65#issuecomment-143542974))
* Remove the KeepAlive option that no longer exist.
* Add Mounted & Unmouted DokanOperation
* Use new CreateFile -> ZwCreateFile - To get CreateFile Parameters from ZwCreateFile, you simply need to call `DokanMapKernelToUserCreateFileFlags` like this:
```
DokanMapKernelToUserCreateFileFlags(
      FileAttributes, CreateOptions, CreateDisposition, &fileAttributesAndFlags,
      &creationDisposition);
```
