## The main class for working with the memory of a specific process. 
### I believe that addresses should be designated with IntPtr type, so all methods where you need to pass the address are of IntPtr type, please do not kill me for this)))
### It has many methods described below.

## ReadBytes(IntPtr address, int size)
> Reads an array of bytes at a specific address.
## WriteBytes(IntPtr address, byte[] buffer) 
> Writes an array of bytes to a specific address.

## Read<T>(IntPtr address)
> Reads a value at a specific address the size of the specified type

## T[] Read<T>(IntPtr address, int count)
### Reads an array of values at a specific address with a specified number.

## Write<T>(IntPtr address, T value)
> Writes a value to a specific address the size of the specified type.

## BlockCopy<TArray>(TArray[] src, int srcOffset, IntPtr dst, int dstOffset, int count)
> Copies an array of elements at a specific address with a certain amount not exceeding the length of the array.

## MemoryCopy(IntPtr src, int srcOffset, IntPtr dst, int dstOffset, int count)
> Copies an array of bytes at the start address to a specific address with a certain number of bytes, which can exceed the type length at a pointer at your own risk.

## Allocator GetAllocator()
> Gets an Allocator class object for deeper work with memory.

## Executor GetExecutor()
> Gets an object of the Executro class to perform functions at a specific address.

## PatternManager GetPatternManager()
> Gets an object of the PatternManager class to search for addresses by patterns.

## ProcessInfo GetProcessInfo()
> Gets an object of the ProcessInfo class to receive some process data.