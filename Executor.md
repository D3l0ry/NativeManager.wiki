### This class is designed to call code at a specific address in the process in which the descriptor is initialized.

## Execute
### A function is intended to call a function at a specific address.
#### The function has two parameters.
* IntPtr address -> The address of the function to call
* IntPtr args -> Pointer to an argument for a function

## CallFunction & CallFunction<T>
### A function is intended to call a function at a specific address.
#### The function has two parameters.
* IntPtr address -> The address of the function to call
* byte[] args -> An array of bytes to load into a piece of memory to get a pointer to.
* T args -> A managed object to convert to a byte array to load into a piece of memory to obtain a pointer. 