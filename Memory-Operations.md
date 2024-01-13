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
