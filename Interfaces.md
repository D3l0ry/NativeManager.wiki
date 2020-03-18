# There are three interfaces defined in the library. They are in the namespace MemoryInteraction.Interfaces.

## Interface ISimpleMemory
This interface contains two methods for reading and writing an array of bytes. 
* bytes[] Read(IntPtr address, int size);
* bool Write(IntPtr address, byte[] value);
### These methods must implement a wrapper for two functions from the Kernel32.dll library (ReadProcessMemory & WriteProcessMemory).

## Interface IAllocator
This interface contains three methods for reading and writing an array of bytes.
* IntPtr Alloc(uint size);
* bool Protect(IntPtr address, uint size, ProtectCode protectCode, out ProtectCode oldProtect);
* bool Free(IntPtr address);
### These methods are designed to allocate memory, change its rights and free memory at an address.

## Interface IMemory
This interface inherits the two interfaces mentioned above.
This interface contains two methods and one property.
* IntPtr Handle{get;} -> Gets the handle to the process.
* T Read<T>(IntPtr address); -> Reads a value at a specific address.
* bool Write<T>(IntPtr address, T value); -> Writes a value to a specific address.
### These methods should be a wrapper for methods from ISimpleMemory that translate bytes into a value.