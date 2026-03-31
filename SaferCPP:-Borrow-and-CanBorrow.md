## Definition of Borrow

A borrow is a pointer or a reference to an object, or a piece of an object.

We say "borrow" in the sense that an object loaned out the pointer or reference, and the loan will expire when its backing storage goes out of scope.

A borrow is *valid* if its loan has not expired. A borrow is *invalid* if its loan has expired.

## Static Borrow Checking

In simple cases, the compiler can check borrows statically:

```cpp
int* test()
{
    int x;
    return &x;
}
```

```
$ clang++ -Wreturn-stack-address -o scratch scratch.cc
scratch.cc:4:13: warning: address of stack memory associated with local variable 'x' returned [-Wreturn-stack-address]
    4 |     return &x;
      |             ^
```

Static reasoning can "see through" struct types:

```cpp
struct Outer {
    int inner;
};

int* test()
{
    Outer outer;
    return &outer.inner;
}
```

```
$ clang++ -Wreturn-stack-address -o scratch scratch.cc
scratch.cc:8:13: warning: address of stack memory associated with local variable 'outer' returned [-Wreturn-stack-address]
    8 |     return &outer.inner;
      |             ^~~~~
```

With the help of the `[[clang::lifetimebound]]` annotation, static reasoning can also "see through" function calls:

```cpp
int* identity(int* ptr [[clang::lifetimebound]])
{
    return ptr;
}

int* test()
{
    int x;
    return identity(&x);
}
```

```
$ clang++ -Wreturn-stack-address -o scratch scratch.cc
scratch.cc:9:22: warning: address of stack memory associated with local variable 'x' returned [-Wreturn-stack-address]
    9 |     return identity(&x);
      |                      ^
1 warning generated.
```

## Interior Destruction

If an object can dynamically destroy an inner piece of itself, then static borrow checking is incomplete:

```cpp
struct Outer {
    ~Outer() { invalidate(); }
    void invalidate()
    {
        delete m_inner;
        m_inner = nullptr;
    }

    int* inner() [[clang::lifetimebound]] { return m_inner; }

private:
    int* m_inner { new int(0) };
};

int test(Outer& outer)
{
    int* inner = outer.inner();
    outer.invalidate();
    return *inner; // <-- Invalid borrow, no warning
}
```

We need dynamic borrow checking instead. `CanBorrow` advertises an API for dynamic borrow checking, and `Borrow<T>` adopts that API.

```cpp
struct Outer : CanBorrow {
    ~Outer() { invalidate(); }
    void invalidate()
    {
        crashIfBorrowed(); // Dynamic check

        delete m_inner;
        m_inner = nullptr;
    }

    int* inner() [[clang::lifetimebound]] { return m_inner; }

private:
    int* m_inner { new int(0) };
};

int test(Borrow<Outer>& outer) // Dynamic borrow
{
    int* inner = outer->inner();
    outer->invalidate(); // <-- CRASH
    return inner;
}
```

Note that, in `Borrow<T>`, `T` is the _owner_ that originates the loan.

A single `Borrow<T>` guards all borrows loaned out by a given `T` in the same scope. Nested `Borrow<T>`'s are allowed but not required.

## Scope of This Document

This document does not address where / how to require
  * CanBorrow conformance
  * crashIfBorrowed()
  * `[[clang::lifetimebound]]`

As with reference counting conformance, we intend to adopt the above manually at first.

This document addresses the question: _if_ we have adopted the above, _then_ where do we require `Borrow<T>`?

## Examples Where `Borrow<T>` Is Not Needed

`Borrow<T>` is not needed when an object does not support the CanBorrow protocol.

```cpp
struct Outer { // Not CanBorrow
...
    int* inner() [[clang::lifetimebound]] { return m_inner; }
...
};

int test(Outer& outer)
{
    int* inner = outer->inner(); // OK
    ...
}
```

`Borrow<T>` is not needed when an object returns a pointer or reference that is not `[[clang::lifetimebound]]`.

```cpp
struct Outer : CanBorrow {
...
    int* inner() { return m_inner; } // Not [[clang::lifetimebound]]
...
};

int test(Outer& outer)
{
    int* inner = outer->inner(); // OK
    ...
}
```

`Borrow<T>` is not needed in a NODELETE scope.

(We may need to update the definition of NODELETE. For example, we may want to include free() as a deleting operation.)

```cpp
struct Outer : CanBorrow {
...
    int* NODELETE inner() [[clang::lifetimebound]] { return m_inner; }
...
};

int test(Outer& outer)
{
    return *outer.inner() + *outer.inner(); // OK
}
```

`Borrow<T>` is not needed more than once in the same scope.

```cpp
struct Outer : CanBorrow {
...
    int* inner() [[clang::lifetimebound]] { return m_inner; }
    int* inner2() [[clang::lifetimebound]] { return m_inner2; }
...
};

int test(Borrow<Outer>& outer)
{
    int* inner = outer->inner(); // OK
    int* inner2 = outer->inner2(); // OK
    ...
}
```

## Examples Where `Borrow<T>` Is Needed

Assuming the above exceptions do not pertain, `Borrow<T>` is required. 

Using a borrow directly across a deleting function call requires `Borrow<T>`:

```cpp
int test(Borrow<Outer>& outer)
{
    int* inner = outer->inner();
    canDelete();
    return *inner; // OK
}
```

Passing a borrow to a function across a deleting function call requires `Borrow<T>`:

```cpp
int test(Borrow<Outer>& outer)
{
    int* inner = outer->inner();
    canDelete();
    use(inner); // OK
}
```

Using a borrow directly in a deleting scope requires `Borrow<T>`:

```cpp
int test(Borrow<Outer>& outer, X* object)
{
    int* inner = outer->inner();
    delete object;
    return *inner; // OK
}
```

## Examples of How To Use `Borrow<T>`

`Borrow<T>` does not copy/move/assign, so each borrow is pinned to a particular scope on the stack. You can pass a reference to a borrow:

```cpp
int test(Borrow<Outer>& outer)
{
    use(outer->inner()); // OK
}
```

You can declare a local borrow:

```cpp
int test(Outer& outerArg)
{
    Borrow outer = outerArg;
    use(outer->inner()); // OK
}
```

Or you can use the borrow() helper function:

```cpp
int test(Outer& outer)
{
    use(borrow(outer)->inner()); // OK
}
```

A guardian `Borrow<T>` also protects an explicitly declared raw pointer or reference to `T`:

```cpp
int test(Borrow<Outer>& outer)
{
    Outer& rawOuter = outer.get();
    use(rawOuter->inner()); // OK
}
```
