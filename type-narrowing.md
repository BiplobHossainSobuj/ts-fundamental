# Type Narrowing in TypeScript: Implementation and Usage

## What is type narrowing?

Type narrowing is the process of reducing a broad type to a more specific type. This can improve safety and error checking.

## Why is narrowing needed?

As we know, TypeScript checks types at compile time, but actual values are known at runtime. Suppose a variable can hold more than one type, like `string | number | undefined`. How can we validate its type to satisfy our business logic properly?

Type narrowing can prevent runtime crashes when multiple or mixed types are possible.

## What does type narrowing solve?

## `type of`
```ts
function printValue(val: string | number) {
  if (typeof val === "string") {
    console.log(val.toUpperCase()); // val is narrowed to string
  } else {
    console.log(val.toFixed(2)); // val is narrowed to number
  }
}
```

The union type `string | number` is narrowed by checking `typeof`. Now we can safely handle both strings and numbers.

### `instanceof` checking

```ts
class Dog {
  bark() {
    console.log("Woof!");
  }
}

class Cat {
  meow() {
    console.log("Meow!");
  }
}

function makeSound(animal: Dog | Cat) {
  if (animal instanceof Dog) {
    animal.bark();
  } else {
    animal.meow();
  }
}
```

Here, the type is narrowed by checking `instanceof`. If the animal is an instance of the `Dog` class, it will bark; otherwise, it will meow.

`in` operator - checks specific property at runtime 
 ```ts
 type Dog = { bark: () => void };
type Cat = { meow: () => void };

function speak(pet: Dog | Cat) {
  if ("bark" in pet) {
    pet.bark(); 
  } else {
    pet.meow();
  }
}
 ```
Here in operator narrowing the type - it checks the key exists or not before using the object.

## Conclusion

### When to use type narrowing

- Union types
- Optional or nullable checks
- Runtime input / schema validations

### When not to use type narrowing

- Single or fixed types
- Clear optional chaining

Think twice before using type narrowing when safety is the priority and the input can have multiple types.
