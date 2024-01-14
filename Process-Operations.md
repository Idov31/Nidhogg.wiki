# Process Protection

Protecting processes from killing and dumping using `PsProcessType` obcallback that runs every time a handle to a process is requested. This feature is not enabled when the driver is loaded reflectively.

## Function Signature

```cpp
OB_PREOP_CALLBACK_STATUS OnPreOpenProcess(PVOID RegistrationContext, POB_PRE_OPERATION_INFORMATION Info)

RegistrationContext [PVOID]			    -- Unused.
Info		    [POB_PRE_OPERATION_INFORMATION] -- Contains important information such as process name, handle to the process, process type, etc.
```

## Usage Example

```sh
# Protect process
NidhoggClient.exe process add <PID>

# Unprotect process
NidhoggClient.exe process remove <PID>
```

## How It Works

The function begins by checking if the operation is a kernel handle operation. If it is, it returns `OB_PREOP_SUCCESS`.

Next, it checks if there are any protected processes. If there are none, it returns `OB_PREOP_SUCCESS`.

The function then gets the process ID of the process object in the Info structure.

It checks if the process ID is in the list of protected processes. If it is, it removes the following permissions from the process:

* `PROCESS_VM_OPERATION`: The ability to perform virtual memory operations.
* `PROCESS_VM_READ`: The ability to read from the process's virtual memory.
* `PROCESS_CREATE_THREAD`: The ability to create a new thread in the process.
* `PROCESS_DUP_HANDLE`: The ability to duplicate the process's handles.
* `PROCESS_TERMINATE`: The ability to terminate the process.
Finally, it returns `OB_PREOP_SUCCESS`.