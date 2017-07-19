Probably the largest hurdle to cross when learning dplug is getting used to working without the runtime enabled.  It may be confusing or even a little frustrating at first, but once you learn a few key tricks, it is a breeze.  Here are some important things to remember when writing Plug-ins with dplug.

## Allocating Memory

### Classes
Since there is no runtime the keyword `new` cannot be used to allocate memory for classes.  Instead classes must be allocated using `auto mallocNew(T, Args...)(Args args)`.

Once you are finished using the class, you may deallocate it using `void destroyFree(T)(T p) if (is(T == class))`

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
Foo foo = mallocNew!(3);

/++ Done using the class so the memory can be freed +/
foo.destroyFree();

```
