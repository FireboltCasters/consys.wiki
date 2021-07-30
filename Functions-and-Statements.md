# Functions

With consys, you can use functions to move more complex expressions out of the constraint and into the code. This is useful in many cases, and can reduce redundancy in your constraints if used correctly. The ideal use of a function is when it can be included in multiple constraints, and it makes those constraints more readable. To add a function to a system of constraints, you can use the ```addFunction``` method, which takes the name of the function and the actual function reference as arguments. In order to demonstrate this, consider the following example:

```typescript
// A simple shop item with a name, description and price
type ShopItem = {
    name: string,
    description: string,
    price: number
};

// This is our constraint system
const shopItemConstraints = new ConstraintSystem<ShopItem, {}>();
```

Now, let's say we have the following requirements:
1) The name and description fields must not be empty.
2) The name must be at least 4 characters long.

Let's start with the first requirement:

```typescript
// This is our constraint
shopItemConstraints.addConstraint({
    constraint: "ALWAYS: NOT_EMPTY($name, $description)",
    message: "Name and description must not be empty."
});

// This is our function
shopItemConstraints.addFunction('NOT_EMPTY', (name: string, description: string) => {
    return name !== '' && description !== '';
});
```

While this would work, this approach has several flaws. Firstly, the function only works for exactly two strings, so it is not really generic. Secondly, all of the actual logic is defined inside of the function and not in the constraint, which makes it hard to change outside of the code. And lastly, the function itself does not give a lot of information about the model, since it only returns either true or false. Let's tackle these issues step by step:

Start by making it more generic.

```typescript
// Separated into two function calls
shopItemConstraints.addConstraint({
    constraint: "ALWAYS: NOT_EMPTY($name) && NOT_EMPTY($description)",
    message: "Name and description must not be empty."
});

// Works for any string now
shopItemConstraints.addFunction('NOT_EMPTY', (str: string) => {
    return str !== '';
});
```

Now, we accept just one string argument, and moved some of the logic into the constraint. But we can do even better than that:

```typescript
// All logic is now in the constraint
shopItemConstraints.addConstraint({
    constraint: "ALWAYS: LENGTH($name) > 0 && LENGTH($description) > 0",
    message: "Name and description must not be empty."
});

// Instead of checking if the string is empty, return the length of the string
shopItemConstraints.addFunction('LENGTH', (str: string) => {
    return str.length;
});
```

We successfully moved all of our logic into the constraint, and the function is defined in a way that makes it useful even in other constraints. This becomes clear when we look at our second requirement, where our function can be reused:

```typescript
// We can use the length function for this
shopItemConstraints.addConstraint({
    constraint: "ALWAYS: LENGTH($name) >= 4",
    message: "Name must at least be 4 characters."
});
```

If we really wanted to minimize code, we could even merge these two constraints together into a single constraint. However, we would lose the ability to differentiate between which constraint was violated.

```typescript
// All in one
shopItemConstraints.addConstraint({
    constraint: "ALWAYS: LENGTH($name) >= 4 && LENGTH($description) > 0",
    message: "Name and description must not be empty and name must at least be 4 characters."
});
```

In general, this principle applies to any program structure and not just constraints, but these examples can sometimes help to see why it's actually useful.

## Statements

Statements are also functions, with the key difference being that they have pre-defined arguments: model and state. This allows them to be used in constraints without parentheses. You can define a statement like this:

```typescript
// Using a statement here
shopItemConstraints.addConstraint({
    constraint: "ALWAYS: ITEM_CONSISTENT",
    message: "Name and description must not be empty and name must at least be 4 characters."
});

// A statement that checks if the item is consistent with our rules
shopItemConstraints.addStatement('ITEM_CONSISTENT', (item: ShopItem) => {
    return item.name.length >= 4 && item.description.length > 0;
});
```

While this is definitely not a good example of when to use a statement, as seen before, you get the idea. In practice, statements have proven to be useful in cases where the constraint itself gets quite large. Imagine a model with several nested fields. Having multiple of these variables in one constraint can result in large constraint strings that are hard to read. It can help to simplify these into a statement:

```typescript
// This can get pretty long
shopItemConstraints.addConstraint({
    constraint: "WHEN($really.deep.nested.long.value > 4): $another.really.deep.nested.long.string > #super.nested.value.that.does.not.stop"
});
```

This example certainly is exaggerated, but it hopefully gets the point across. Let's make those expressions a bit shorter and more readable:

```typescript
// More readable constraint
shopItemConstraints.addConstraint({
    constraint: "WHEN(MODEL_VALUE > 4): MODEL_STRING > STATE_STOP"
});

shopItemConstraints.addStatement('MODEL_VALUE', (model: Model) => {
    return model.really.deep.nested.long.value;
});

shopItemConstraints.addStatement('MODEL_STRING', (model: Model) => {
    return model.another.really.deep.nested.long.string;
});

shopItemConstraints.addStatement('STATE_STOP', (model: Model, state: State) => {
    return state.super.nested.value.that.does.not.stop;
});
```

Another good use case for statements is the activation part of a constraint. You can think of constraints that should only apply on certain days of the week. Here, you could define a statement for each day:

```typescript
// Only true on sundays
shopItemConstraints.addStatement('SUNDAY', () => {
    return new Date().getDay() === 0;
});

// It is not allowed to work on a sunday
shopItemConstraints.addConstraint({
    constraint: "SUNDAY: $workDuration == 0"
});
```