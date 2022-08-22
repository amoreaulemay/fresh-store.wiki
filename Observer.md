Template to create a new observer.

## Implementation

```ts
interface Observer<T> {
    update(subject: Store<T>): void;
}
```

The [`Store`](https://github.com/amoreaulemay/fresh-store/wiki/Store) will trigger the method `update` when [`Store.set()`](https://github.com/amoreaulemay/fresh-store/wiki/Store#set) or [`Store.notify()`](https://github.com/amoreaulemay/fresh-store/wiki/Store#notify) are triggered.

## Methods
### Update

```ts
update(subject: Store<T>): void;
```

#### Parameters

- `subject: Store<T>`

    > The [`Store`](https://github.com/amoreaulemay/fresh-store/wiki/Store) the observer is attached to.

## Example Observer
```ts
class ConcreteObserver implements Observer<number> {
    public update(subject: Store<number>) {
        console.log(subject.state);
    }
}
```
