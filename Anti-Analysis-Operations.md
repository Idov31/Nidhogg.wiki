# ETWTI Tampering

Disabling / Re-enabling ETW (Event tracing for Windows) threat intelligence provider.

## Function Signature

```cpp
NTSTATUS AntiAnalysis::EnableDisableEtwTI(bool enable)

enable	[bool]	   -- Whether to enable or disable ETWTI.
```

## Usage Example

```sh
# Disable ETWTI
NidhoggClient.exe etwti disable

# Enable ETWTI
NidhoggClient.exe etwti enable
```

## How It Works

The function begins by dynamically locating the `KeInsertQueueApc` system routine as a starting point to search for the ETWTI provider handle. If this routine cannot be found, the function returns `STATUS_NOT_FOUND`.

Next, the function attempts to find a specific pattern in memory (`EtwThreatIntProvRegHandleSignature1` or `EtwThreatIntProvRegHandleSignature2`) within a certain distance from the `KeInsertQueueApc` address. If neither pattern is found, the function returns `STATUS_NOT_FOUND`.

The function then calculates the address of `etwThreatIntProvRegHandle` and gets the offset of the `enableProviderInfo` and `etwThreatIntLock` from this address. If either offset is unsuccessful, the function returns `STATUS_UNSUCCESSFUL`.

If the `etwThreatIntLock` was found, the function acquires an exclusive lock on it.

Depending on the enable parameter, the function either copies the value of `this->PrevEtwTiValue` to `enableProviderInfo->IsEnabled` and then sets `this->PrevEtwTiValue` to 0 (if enable is true), or reads the value of `enableProviderInfo->IsEnabled` into `this->PrevEtwTiValue` and then sets `enableProviderInfo->IsEnabled` to 0 (if enable is false).

Finally, if the `etwThreatIntLock` was acquired earlier, the function releases it and returns the status of the last operation.