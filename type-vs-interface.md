# Difference Between Type Aliases and  Interfaces in TypeScript & Their Usage

## What is a type alias?

A type alias is a way of giving a name to a type. It works a little like a variable, but it describes a type instead of storing a value.

```ts
type Coordinate = {
  latitude: number;
  longitude: number;
};
```

`Coordinate` is a type for an object with `latitude` and `longitude` properties, both of which are numbers.

```ts
type EmployeeId = number | string;
```

## What is an interface?

An interface is a blueprint for the shape of an object or class. It defines a contract with required or optional properties and methods.It is designed to define a shape of an object and it does not care about implementations.

```ts
interface Course {
  title: string;
  students: number;
  isPublished: boolean;
  availability(): boolean; // method signature
}
```

`Course` describes the shape a course object or class should have. An interface can be extended when you need to build on that shape.

## Key differences

A type alias can give a name to different kinds of types, while an interface is mainly used to describe an object’s shape.

For example, a union of possible statuses can be created with a type alias:

```ts
type Status = "pending" | "approved" | "rejected";
```

You can’t define this kind of union with an interface.

Interfaces can extend other interfaces using `extends`. Type aliases don’t use `extends`, but you can combine types with an intersection (`&`):

```ts
interface DsaCourse extends Course {
  credit: number;
}

type Location = Coordinate & {
  address: string;
};
```

## Conclusion - When to use each

### Use an interface for:

- Defining object shapes that might need extension
- Creating contracts for classes to implement
- Working with object-oriented design patterns
- Building public APIs that consumers might need to extend

### Use a type alias for:

- Creating unions or intersections
- Defining function types
- Creating mapped types
- Working with tuples and arrays
- Handling more complex type manipulations
