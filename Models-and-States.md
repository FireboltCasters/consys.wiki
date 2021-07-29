# Models

A model is the part of the program that is going to be evaluated. This can be anything from user definitions to table entries. Any object that has to follow a particular set of [rules](https://github.com/FireboltCasters/consys/wiki/Constraints). Note that while arrays can be included in the model, there is currently no way to access arrays inside of a constraint. Here are some example models:

```typescript
// A simple user with firstName, lastName and age
type User = {
    firstName: string,
    lastName: string,
    age: number
};

// An appointment with a location and time
type Appointment = {
    location: string,
    time: Date
};

// A movie with nested fields
type Movie = {
    title: string,
    plot: {
        description: string,
        holes: number
    },
    // possible, but no access in constraint
    actors: string[]
};
```

## States

States are a special kind of model. In general, they can be used to encapsulate fields which are not part of the actual model that is evaluated. That means they should ideally include parameters that can be shared across multiple model evaluations. Again, an example should give you an idea of why states are useful:

```typescript
// This is our model
type Point = {
    x: number,
    y: number
};

// This is our state
type Cursor = {
    currentX: number,
    currentY: number
};

// Let's define a system
const pointConstraints = new ConstraintSystem<Point, Cursor>();
```

So far so good, but you might wonder why we don't just merge together these fields into a single model as shown below. This would make the extra state obsolete and reduce code complexity, right?

```typescript
// Merged point and cursor models
type Model = {
    point: {
        x: number,
        y: number
    },
    cursor: {
        currentX: number,
        currentY: number
    }
};
```

Well, not exactly. The reason why this can cause problems is this: There can be multiple points, but only one cursor. Consider the following constraint:

```typescript
// Check if the point is above the cursor position
pointConstraints.addConstraint({
    constraint: "ALWAYS: $x > #currentX"
});
```

Now let's say we have a large number of points that we want to check:

```typescript

// Let's create an array with 100 points
let points: Point[] = [];

for (let i = 0; i < 100; i++) {

    // Generate a random point
    let point: Point = {
        x: Math.random(),
        y: Math.random()
    };

    points.push(point);
}

// This is our current state
let cursor: Cursor = {
    currentX: getMouseX(),
    currentY: getMouseY()
};

// We can evaluate all points in one call
let reports: Report<Point, Cursor>[] = pointConstraints.evaluate(points, cursor);
```

Using a merged model, this would not be as straight forward. We would have to include the current cursor position in every point instance, which is not really intuitive.