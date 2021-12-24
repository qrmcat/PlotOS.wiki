## This api can create processes from a string function or a file. It can also list all of the processes that are currently running and find a process by a thread. This is almost the core of the OS.

### `process.findByThread(_thread_ thread)`
Finds a process by a thread.

### `process.isProcess()`
Returns true if the current thread is a process else returns nil.

### `process.new(_string_ name, _string_ code, _unused_ perms, ...)`
Creates a new process from the parameter _code_ with the name of _name_.

### `process.load(_string_ name, _string_ absoluteFilePath,_unused_ perms, ...)`
Creates a new process from the file at _absoluteFilePath_ with the name of _name_.

### `process.getIdleTime()`
Returns the idle time.

> ### process.getIdlePercentage()
Returns the idle precentage.

> ### process.getAvgIdleTime()
Returns the average idle time.

> ### process.getAvgIdlePercentage()
Returns the average idle percentage.

> ### process.list()
Returns a list of all processes.