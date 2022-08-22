Template to create a new observer.

## Implementation

```ts
interface Observer<T> {
    update(subject: Store<T>): void;
}
```

The `Store` will trigger the method `update` when `Store.set()` or `Store.notify()` are triggered.

## Methods
### Update

```ts
update(subject: Store<T>): void;
```

#### Parameters

- `subject: Store<T>`

    > The store the observer is attached to.

## Example Observer
```ts
class ConcreteObserver implements Observer<number> {
    public update(subject: Store<number>) {
        console.log(subject.state);
    }
}
```
