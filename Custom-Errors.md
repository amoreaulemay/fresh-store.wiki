Here is the documentation on the different types of errors that the framework can generate.

## DuplicateObserverError

```ts
class DuplicateObserverError extends Error {
    constructor();
}
```

Error that is triggered when a duplicated observer is being attached to a store.

### Extends
`Error`

### Constructors
```ts
new DuplicateObserverError()
```

## MemoryAllocationError

```ts
class MemoryAllocationError extends Error {
    constructor();
}
```

Error that is triggered when attempting to insert a store at an address that was already allocated, without explicit override.

### Extends
`Error`

### Constructors
```ts
new MemoryAllocationError()
```

## NullPointerError

```ts
class NullPointerError extends Error {
    constructor();
}
```

Error that is triggered when attempting to access a memory address that is unallocated.

### Extends
`Error`

### Constructors
```ts
new NullPointerError()
```

## UnknownObserverError

```ts
class UnknownObserverError extends Error {
    constructor();
}
```

Error that is triggered when a non-existing/non-attached observer is being detached from a store.

### Extends
`Error`

### Constructors
```ts
new UnknownObserverError()
```