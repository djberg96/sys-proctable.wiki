Starting in version 1.2, the arguments to the `ps` method will change. Instead of taking an optional pid, it will switch to using keyword arguments. This allows greater flexibility in terms of internal semantics that users can take advantage of. Mainly this would allow platforms to skip over certain bits of data collection they don't need in order to reduce memory and/or increase performance.

So, instead of `ProcTable.ps(1234)` it will become `ProcTable.ps(pid: 1234)`

On Windows, instead of `ProcTable.ps(1234, some_host)` it will become `ProcTable.ps(pid: 1234, host: some_host)`

Options will either be tailored to specific platforms, or simply ignored depending on the underlying implementation. For example, you could still write cross-platform code like so:

`ProcTable.ps(pid: 1234, smaps: false)`

This would only affect platforms that collect smaps information. On other platforms, that option would simply be ignored.