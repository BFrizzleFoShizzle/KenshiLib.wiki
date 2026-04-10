## What is function hooking?
Function hooking (or detouring) is a code injection technique that allows programmers to intercept calls to a compiled function at runtime. It effectively allows you to replace a function in memory with your own, while still allowing you to call the original function. KenshiLib comes with a function hooking implementation, defined in `functions.h`.

## Hooking in KenshiLib
KenshiLib's hooking implementation has some unique quirks that you should be aware of. 

Firstly, the hooking system KenshiLib uses is explicitly designed to handle multiple plugins hooking the same function, but many other hooking libraries are not. Because of this, using 3rd-party hooking libraries can interfere with and break KenshiLib's hooking system, causing compatibility issues with other plugins. Please only use KenshiLib's hooking system.

Secondly, KenshiLib's system for exporting internal Kenshi functions works by defining a stub for each function inside KenshiLib that passes the call on to Kenshi's internal function. That is to say, when you call an internal Kenshi function exported by KenshiLib, the call goes to an address in `KenshiLib.dll` which then forwards the call to the actual function address in `Kenshi_x64.exe`. Because of this, if you try to hook one of Kenshi's functions via it's KenshiLib definition, you'll actually end up hooking the forwarding stub in `KenshiLib.dll` instead of the actual address in `Kenshi_x64.exe`, which is almost certainly not what you want. In order to get the actual address in `Kenshi_x64.exe` you have to pass the stub address to `KenshiLib::GetRealAddress()` defined in `Functions.h`.

E.g. instead of:  
`KenshiLib::AddHook(&Character::getName, ..., ...);`  
Do:  
`KenshiLib::AddHook(KenshiLib::GetRealAddress(&Character::getName), ..., ...);`

It's also important to note that `GetRealAddress()` should only be used for functions with addresses in `Kenshi_x64.exe`. So for example, you should not call `GetRealAddress()` on Ogre functions as they're exported by Ogre in `OgreMain_x64.dll`. As a general rule, functions defined in the headers in the `kenshi` include folder require `GetRealAddress()`, almost all other functions do not.

The current `GetRealAddress()` implementation also breaks if `whole program optimization` is disabled in your compilation settings (this commonly occurs in `Debug` builds).

There are some function types that C++ doesn't allow you to get the address of (constructors, destructors, virtual methods, etc). KenshiLib creates an extra definition for these methods with the same address to work around this. 
| Method type | Hookable definition name |
|-------------|--------------------------|
| Constructor | \_CONSTRUCTOR            |
| Destructor  | \_DESTRUCTOR             |
| Virtual     | \_NV\_[function name]    |

E.g. to hook a class constructor:  
`KenshiLib::AddHook(GetRealAddress(&Class::_CONSTRUCTOR), ..., ...);`  

If multiple plugins hook the same function, calling the "continue" function pointer will call the next hook instead of the original implementation. E.g. if plugin A hooks function F and plugin B hooks the same function and both hooks call the continue function, calls to F will go (B hook) -> (A hook) -> (original F). This also means both plugins are able to drop the call to F. Also if plugin b calls the continue function outside of it's hook, it will call (A hook) -> (original F) and if plugin B calls the continue function outside of it's hook, it'll call (original F) without triggering either plugin A or B's hooks.

## General hooking advice
Most commonly, hooks are used to inject your code as a wrapper around another function.
```
void* someFunction(void* arg1) { ... };

void* (*someFunction_orig)(void* arg1);
void* someFunction_hook(void* arg1)
{
	// you can edit state or args before the call
	void* returnVal = someFunction_orig(arg1); // call the original
	// you can edit state or return value after call
	return returnVal;
}

// add the hook (GetRealAddress() is required for KenshiLib exports of internal Kenshi functions)
`KenshiLib::AddHook(GetRealAddress(&somemFunction, &someFunction_hook, &someFunction_orig);`  
```
You can also call the hooked function multiple times in your hook, or drop the call to the original entirely and reimplement the function from scratch yourself.

It is important to be aware that your hook needs to have the same [calling conventions](https://learn.microsoft.com/en-us/cpp/build/x64-calling-convention?view=msvc-170) as the function being hooked. For class/struct member functions, you need to add a first argument containing the `this` pointer. The `this` pointer must also be passed to the continue function when called.
```
struct A
{
	void fun(void* arg1);
}

void (*fun_orig)(A* thisptr, void* arg1);
void fun_hook(A* thisptr, void* arg1)
{
	fun_orig(thisptr, arg1);
}
```
This is not required for static functions.  
There are more requirements for member functions that return struct/class types by value (TODO the return value has to be converted to a pointer and the address of the return value is passed in as an arg, I need to check what the arg order is because I remember it being werid).

You should also know that a virtual function hook will trigger for all classes that inherit the implementation of that function. i.e your hook will also apply to all child classes that don't override the method.

## Advanced methods
KenshiLib doesn't currently export VMT symbols. If you have a need for VMT hooks, let me know and we can talk about it.