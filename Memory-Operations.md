# Function Patching

Patching a function inside a usermode module, can either use built in patches for AMSI and ETW or your own.

## Function Signature

```cpp
NTSTATUS MemoryUtils::PatchModule(PatchedModule* ModuleInformation)

ModuleInformation [PatchedModule*] -- Pointer to a PatchedModule structure that contains information about the module to be patched.
```

## Usage Example

```sh
# Patching AMSI
NidhoggClient.exe patch <PID> amsi

# Patching ETW
NidhoggClient.exe patch <PID> etw

# Patch arbitrary module
NidhoggClient.exe patch <PID> <Module Name> <Function> <Patch comma separated>
```

## How It Works

The function begins by copying the module name and function name from the `ModuleInformation` structure to local variables.

Next, it looks up the target process using the process ID from the `ModuleInformation` structure.

The function then attaches to the target process and retrieves the base address of the module to be patched.

If the module base address is successfully retrieved, the function gets the address of the function to be patched within the module.

Finally, the function patches the module by writing the patch data from the `ModuleInformation` structure to the function address in the target process, and then detaches from the target process.

If any of the steps fail, the function returns an error status. Otherwise, it returns the status of the patch operation.

***

# Shellcode Injection

Injecting a shellcode to usermode process via either APC or remote thread.

## Function Signature

```cpp
NTSTATUS MemoryUtils::InjectShellcodeAPC(ShellcodeInformation* ShellcodeInfo)

NTSTATUS MemoryUtils::InjectShellcodeThread(ShellcodeInformation* ShellcodeInfo)

ShellcodeInfo [ShellcodeInformation*] -- Pointer to a ShellcodeInformation structure that contains all the information regarding the injected shellcode.
```

## Usage Example

```sh
# Inject shellcode with remote thread
NidhoggClient.exe shinject thread <PID> <PATH>

# Inject shellcode with APC
NidhoggClient.exe shinject apc <PID> <PATH>
```

## How It Works

### APC Injection

The function begins by looking up the target process using the process ID from the `ShellcodeInfo` structure.

Next, it finds an APC suitable thread (alertable thread, non GUI) in the target process.

The function then opens the target process and allocates memory for the shellcode.

If the memory is successfully allocated, the function writes the shellcode to the allocated memory in the target process.

The function then creates two `APCs`: a preparation APC and the shellcode APC. The preparation APC is used to prepare the target thread for the shellcode APC.

The function then inserts the shellcode APC and the preparation APC into the APC queue of the target thread.

If the target thread is terminating, the function sets the status to `STATUS_THREAD_IS_TERMINATING`.

Finally, the function cleans up by freeing any allocated memory and closing any opened handles, and then returns the status of the operation.

### Thread Injection

The function begins by looking up the target process using the process ID from the `ShellcodeInfo` structure.

Next, it opens the target process and allocates memory for the shellcode.

If the memory is successfully allocated, the function writes the shellcode to the allocated memory in the target process.

The function then changes the previous mode to `KernelMode` and creates a new thread in the target process using `NtCreateThreadEx`, after the function is executed the previous mode is returned to the original value. The start routine of the new thread is the address of the injected shellcode.

If the thread is successfully created, the function closes the thread handle.

If the shellcode injection fails at any point, the function frees the allocated memory and closes any opened handles.

Finally, the function dereferences the target process and returns the status of the operation.
