Probably the largest hurdle to cross when learning Dplug is getting used to working without the runtime enabled.  It may be confusing or even a little frustrating at first, but once you learn a few key tricks, it's a breeze.  Here are some important things to remember when writing Plug-ins with Dplug.

## Allocating Memory

### Classes
Since there is no runtime enabled (hence no GC) the keyword `new` cannot be used to allocate memory for classes.  Instead classes must be allocated using `auto mallocNew(T, Args...)(Args args)`.

Once you are finished using the class, you may deallocate it using `void destroyFree(T)(T p)`

_**Example:**_
```D
class Foo
{
public:
    this(int i)
    {
        f = i;
    }
private:
    int f;
}

/++ create a new object of type foo and pass 3 to it's constructor +/
Foo foo = mallocNew!Foo(3);

/++ Done using the class so the memory can be freed +/
foo.destroyFree();

```

## Standard Library
One disadvantage to using @nogc is that it makes much of the standard library off limits.  If you are unsure of what you can and can't use, you can check the documentation here [Phobos Documentation](https://dlang.org/phobos/), if the function is `nothrow @nogc` then it can be used.  Most of the `core` modules can be used, and everything in `core.stdc` is `nothrow @nogc`.

## CTFE
An exception to these rules is when using CTFE(Compile-Time Function Evaluation).  Since the D runtime is available during compile time, it is possible to use functions that aren't @nogc, the new keyword, dynamic arrays, etc.

Another exception is host application (using dplug:host), will have the runtime enabled.

In general, `nothrow @nogc` code can be used both by regular code using the runtime and `nothrow @nogc` code.