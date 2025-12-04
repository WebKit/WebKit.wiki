# SaferCPP: Borrowed Pointer Use After Destruction

## Destruction

We say that a program **destroys** T when the program invalidates the storage for T. 

Going out of scope **destroys** T:

```
{
    T t;
} // Destroys t
```

Destroying an object that owns T **destroys** T:

```
struct Owner {
    T t1;
    std::unique_ptr<T> t2;
};

{
    Owner o;
} // Destroys o, t1, and t2
```

These expressions also **destroy** T:

* `delete &T`
* `free(&T)` 
* `T.~T() // if T has a non-trivial destructor` 


After destruction of T, use of any pointer to T is a memory safety error.

## Independent Lifetime

We say that an object has **independent lifetime** when it is allocated on the heap and it provides an interface to prevent, or at least observe, its destruction.

When T has independent lifetime, a pointer to T can always use T’s interface to avoid use after destruction, independent of any scope or other object. 

For objects with **independent lifetime**, WebKit SaferCPP rules out use after destruction using reference counted pointers, checked pointers, and weak pointers. 

## Owner and Borrowed Lifetime

We say that an object has an **owner** when the object does not have **independent lifetime**. And we say that a pointer to such an object has **borrowed lifetime**. The pointer’s lifetime is borrowed in the sense that the **owner** must have leant the pointer out, and we expect the loan to end at some point.

Usually, an object is owned by another object:

```
struct Owner {
    T t;
};

{
    Owner o; // o owns t
    T* tp = &o.t; // tp has borrowed lifetime (borrowed from o)
}
```

In the trivial case, an object owns itself:

```
{
    T t; // t owns itself
    T* tp = &t; // tp has borrowed lifetime (borrowed from t)
}
```

A borrowed pointer to T cannot extend T’s lifetime or observe T’s destruction:

```
T* tp;
{
    T t;
    tp = &t; // tp has borrowed lifetime (borrowed from t)
} // Destroys t, but tp is unable to stop it, and unaware
```

## Borrowed Lifetime: Owner Destruction

WebKit SaferCPP has a pretty good story for ruling out owner destruction:

* Every owner has a local scope. Either an owner is declared in local scope or, when an owner has **independent lifetime**, WebKit SaferCPP establishes a local scope by requiring a local smart pointer.
* `[[clang::lifetimebound]]` annotates the link from an owner to a borrowed pointer.
*  `-`[`Wdangling`](https://clang.llvm.org/docs/DiagnosticsReference.html#wdangling) uses `[[clang::lifetimebound]]` links to verify that a borrowed pointer’s scope does not exceed its owner’s scope. The upcoming [`-Wexperimental-lifetime-safety`](https://github.com/llvm/llvm-project/commit/3076794e924f) strengthens this approach significantly.

However, there’s a hole: these features only rule out an owner’s *destruction*, but not changes interior to an owner that can destroy owned objects. 

## Borrowed Lifetime: Owner Interior Destruction

We say that an expression **destroys the interior** of owner O when the expression destroys one or more objects owned by O but does not destroy O. 

All of these expressions **destroy the interior** of O:

* `vector.pop()`
* `vector.push(...) // may or may not destroy, depending on resizing logic`
* `hashMap.remove()` 
* `hashMap.add(...) // may or may not destroy, depending on resizing logic`
* `stringBuilder.shrink(...)`


After a program destroys the interior of O, use of any pointer borrowed from O is a memory safety error. For example:

```
std::span<uint8_t> span = vector.span();
...
oops(vector);
...
span[0] = 42; // Use after interior destruction

void oops(Vector<uint8_t>& vector) {
    vector.append(1); // Interior destruction
}
```

## Why Permit Interior Destruction?

We say that O permits **interior destruction** if O contains an object T that can be destroyed without destroying O, and T does not have **independent lifetime**.

In this example, O permits **interior destruction**:

```
class O : public RefCounted<O> {
    T* t() { return m_t.get(); } // Returns a pointer to O’s interior
    void clearT() { m_t = nullptr; } // Outstanding uses of t() are now undef

private:
    std::unique_ptr<T> m_t;
};
```

In this example, O does **not** permit **interior destruction**:

```
class O: public RefCounted<O> {
public:
    T* t() { return m_t.get(); } // Returns a pointer with independent lifetime
    clearT() { m_t = nullptr; } // Outstanding uses of t() are still perfectly fine

private:
    RefPtr<T> m_t;
};
```

Many objects do not permit **interior destruction**. WebKit SaferCPP prefers to eliminate interior destruction by changing an interior object to have **independent lifetime**. 

However, independent lifetime is extremely awkward for certain types, such as:

* Vector
* HashMap
* StringBuilder

For example, if Vector separately managed the lifetime of its backing store, then statements such as

```
int i = vector[0];
```

would become something like

```
std::pair<RefPtr, int&> lifetimeAndI = vector[0];
```

The amount of code that would need to change, and the performance cost of turning every Vector load into a load-and-reference-count, likely render this design impractical.

We can sometimes side-step **interior destruction** by changing an object’s interface to return a copy instead of a pointer.

However, returning a copy is simply incorrect for certain types, like `WebGPU::Buffer`:

```
class Buffer : public RefCounted<Buffer> {
    // Returns a view into a GPU texture -- what would copying this even mean???
    std::span<uint8_t> getBufferContents();
};
```

And copies are sometimes prohibitively expensive:

```
Vector<char8_t> vector(1024 * 1024);
...
// A copy here would not meet WebKit's performance goals
return countLeadingSpaces(vector.span());
```

So we need a strategy for protecting borrowed pointers against interior destruction. 

## Problem Statement

WebKit SaferCPP does not currently prevent borrowed pointer use after destruction.

Swift and Rust prevent borrowed pointer use after destruction through a system called “exclusive access”. Exclusive access requires that, when a named variable that can mutate O is in scope (whether or not the mutation can destroy O or the interior of O), no pointer borrowed from O may exist in scope or in any caller scope. Exclusive access rules out use after destruction, and also some unrelated bugs concerning data races and logic errors. 

Unfortunately, exclusive access is not possible in C++ — or, rather, it is totally possible, and Sean Baxter [implemented it](https://cppcast.com/safe-borrow-checked-cpp/), but the C++ Standards Committee rejected [his proposal](https://safecpp.org/draft.html), and also passed a [resolution](https://www.open-std.org/jtc1/sc22/wg21/docs/papers/2024/p3466r0.pdf) saying that no similar proposals may be considered. And since tracking exclusive access requires substantial syntax-level changes, WebKit SaferCPP cannot add it on the side through static analysis.

So, how do we prevent borrowed pointer use after destruction in C++ and Swift-C++, without the help of exclusive access?

## Proposed Solution: Exclusive Destruction

We can require that, when destruction or interior destruction of O happens, no pointers borrowed from O exist. 

Because this requirement is similar to exclusive access, but narrower, we call it exclusive destruction. Destruction excludes borrowing — and vice versa. 

WebKit SaferCPP already knows how to rule out destruction of O. 

Ruling out interior destruction of O requires a new runtime check. (Perhaps surprisingly, given its reputation as a zero cost abstraction, exclusive access depends on a very similar runtime check.)

First we need to know when an outstanding borrow might exist. We can use `BorrowScope<T>` for this purpose.

```
{
    // Borrows from vector are safe in this scope
    BorrowScope<Vector<uint8_t>> vector = owner->vector();
    {
        // Nested scope is allowed
        BorrowScope<Vector<uint8_t>> vector2 = vector;
    }
    
    auto& x = vector[0] // Safe borrow from vector
    vector.clear() // Runtime trap
}
```

`BorrowScope<T>`  declares a scope in which borrows from `T` are allowed and interior destruction of `T` is excluded.

```
// Explanatory implementation — not optimized
template<typename T> class BorrowScope {
public:
    BorrowScope(T& t) : m_t(t) { t.borrow(); }
    ~BorrowScope() { t.unborrow(); }
    
    T& get() [[clang::lifetimebound]] { return m_t; }
    T* operator->() [[clang::lifetimebound]] { return &m_t; }

private:
    T& m_t;
};
```

To be eligible for `BorrowScope<T>`, a type must conform to the `CanMakeBorrowScope` concept. 

```
// Explanatory implementation — not optimized
template<typename T> class Vector {
    // CanMakeBorrowScope conformance
    void pushBorrowScope() { ++m_borrowScopeCount; }
    void popBorrowScope() { --borrowScopeCount; }
    bool hasBorrowScope() { return !!borrowScopeCount; }
};
```

Finally the type must guard all functions that perform interior destruction:

```
void Vector::push(const T&) {
    // Verify exclusive destruction
    RELEASE_ASSERT(!hasBorrowScope());
    ...
}
```

It is a matter of taste whether `Vector::push()` should always assert, or only assert in the case where it actually reallocates its backing buffer. Always asserting may be more predictable.

It is a matter of taste whether an owner that contains a `CanMakeBorrowScope` type should offer an interface that returns (a) that type or (b) values borrowed from that type. If the owner chooses (b), the requirement is that the owner must forward all `BorrowScope` operations to its contained type.

```
// Option A: OK -- Vector provides BorrowScope
class Owner {
    Vector<T>& vector() [[clang::lifetimebound]] { return m_vector; }
private:
    Vector<T> m_vector;
};

// Option B: OK -- Owner provides BorrowScope and forwards to Vector
class Owner {
    void pushBorrowScope() { m_vector.pushBorrowScope(); }
    void popBorrowScope() { m_vector.popBorrowScope(); }
    bool hasBorrowScope() { return m_vector.hasBorrowScope(); }

    std::span<T> span() [[clang::lifetimebound]] { return m_vector.span(); }
private:
    Vector<T> m_vector;
};

// Error: Don't do this!
// Error: Owner provides BorrowScope but does not forward to Vector
// Error: Borrowing Owner does not rule out interior destruction of Vector
class Owner : public CanMakeBorrowScope {
    std::span<T> span() [[clang::lifetimebound]] { return m_vector.span(); }
private:
    Vector<T> m_vector;
};
```

Because destruction includes interior destruction, `BorrowScope<T>` happens to rule out destruction of `T`. However, that is not the point of `BorrowScope<T>`. WebKit SaferCPP rules out destruction of `T` by ruling out destruction (and interior destruction, if needed) of T’s *owner*. `BorrowScope<T>` rules out destruction interior to `T`. 

## Static Analysis

We need static analysis to verify safe borrowing scopes.

Until now, WebKit SaferCPP static analysis has focused on protecting `T*`. But protecting `T*` is not sufficient for safe borrowing. For example:

```
// RefCounted example
std::span span = a->b()->dataSpan();
// b() is not in scope here, so static analysis of B* would not know to require RefPtr<B>
a->b()->clearData(); // Oops! 'span' can point to destroyed objects

// BorrowScope example
std::span span = owner->vector().span();
// vector() is not in scope here, so static analysis of T* would not know to require BorrowScope<Vector>
owner->vector().clear(); // Oops! 'span' can point to destroyed objects
```

Now static analysis must also identify uses of _values that are marked `[[clang::lifetimebound]]` to_ `_T_`. 

Some examples of values that are marked `[[clang::lifetimebound]]` to `T`:

```
class T {
    U& T::u() [[clang::lifetimebound]];
};
U& u = t->u(); // 'u' is marked lifetimebound to t

U& getU(T& [[clang::lifetimebound]]);
U& u = getU(t); // 'u' is marked lifetimebound to t
```

Crucially, we are *not* asking static analysis to mimic the control flow or data flow analysis performed by  `-`[`Wdangling`](https://clang.llvm.org/docs/DiagnosticsReference.html#wdangling) and [`-Wexperimental-lifetime-safety`](https://github.com/llvm/llvm-project/commit/3076794e924f). We are *only* asking static analysis to observe when a return value declares that it carries the `[[clang::lifetimebound]]` attribute.

In a non-trivial scope, if a _value U is marked `[[clang::lifetimebound]]` to_ `_T_`:

* If `T` conforms to a smart pointer protocol, static analysis must require an overlooking smart pointer for `T`. This rules out destruction of `U`.
* If a borrow `B`  is marked `[[clang::lifetimebound]]` to `U` and `U` conforms to `CanMakeBorrowScope`, static analysis must require an overlooking `BorrowScope<U>`. This rules out destruction of `B`.
    * Note: A `U*` function argument is *not* proof of an existing `BorrowScope<U>`. This is in contrast to how smart pointers work. We can’t require a caller to hold a `BorrowScope<U>` because doing so would make it impossible for any callee to perform interior destruction.
        * `Example:` 
        * `void append(Vector& v, int i) { ... } // This would always ASSERT :(` 
    * If a callee prefers to reuse a caller’s `BorrowScope<U>`, we can experiment with `WTF_GUARDED_BY` as proof of caller borrow scope.

Additional details that would benefit from static analysis, at lower priority:

* An interface that returns a pointer or reference to T, where T does not have independent lifetime, should be marked `[[clang::lifetimebound]]`
* An interface that returns a view type, like `std::span` or `StringView`, should be marked `[[clang::lifetimebound]]`
* A value marked `[[clang::lifetimebound]]` should not be passed as a function argument, unless the corresponding function parameter is marked `noescape` or `[[clang::lifetimebound]]` (since doing so would silently drop the `[[clang::lifetimebound]]` attribute).
* A `CanMakeBorrowScope` type should `RELEASE_ASSERT` inside any function that destroys

## Alternatives Considered

Should we create a type such as `struct { BorrowScope<U> borrowScope; V& borrow }`, which can be returned up-stack or even stored to the heap? Possible reasons not to:

* If stored in the heap, crash reports triggered by interior destruction will be impossible to debug — we learned that with CheckedPtr 1.0
* Requires the `CanMakeBorrowScope` implementation to be a counter instead of a bit, which may be too expensive
* Diverges from Swift’s design


