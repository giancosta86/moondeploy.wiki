MoonDeploy's per-user settings can be changed by creating a file having the following path:

> *HOME_DIRECTORY*/**.moondeploy.json**

It should follow the standard JSON format, having this structure:

```json
{
	"GalleryDir":    "Path to the gallery dir",
	"BufferSize":    1048576,
	"LoggingLevel":  "INFO",
	"SkipAppOutput": false
}
```

Of course, the items can appear in any order and any of them can be missing.

Generally speaking, you should only consider:

* **SkipAppOutput**: if set to **true**, will prevent MoonDeploy from capturing the output of the launched application. The default is **false**, so failures while the application loads will be captured and printed out. You might want to set it to **true** when running *very* verbose applications.


The other parameters should only be changed in particular situations:

* **GalleryDir**: overrides the default gallery dir - which is the **apps** subdirectory of MoonDeploy's directory

* **BufferSize**: is the size in bytes of the buffer employed while performing I/O and network operations - the default is 524288 - that is, 512 KB.

* **LoggingLevel**: can be used to filter the log output. It can be **debug**, **info**, **notice**, **warning**, **error** or **critical** (case-insensitive); declaring a logging level will make MoonDeploy only print out messages having equal or more severe level.