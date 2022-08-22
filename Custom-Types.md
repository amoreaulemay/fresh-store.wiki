Helper types/aliases

# AnyStore

```ts
import { type AnyStore } from "https://deno.land/x/fresh_store@v1.0.1/mod.ts";
```

Convenience type for a `Store` of `any` type.

## Implementation

```ts
type AnyStore = Store<any>;
```

# Pointer

```ts
import { type Pointer } from "https://deno.land/x/fresh_store@v1.0.1/mod.ts";
```

Convenience type alias for a pointer.

## Implementation

```ts
type Pointer = string;
```