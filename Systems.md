# Concept

Initially, **consys** was created to serve a very specific use case: 

_Determine if a given model satisfies a set of rules, where the rules must be serializable and are always able to change_. 

With that goal in mind, a custom domain specific language has proven to be most effective for the rule definitions. For the actual program structure, the most obvious approach was to have a system which, when supplied with a set of these rules ([constraints](https://github.com/FireboltCasters/consys/wiki/Constraints)) and an instance of a [model](https://github.com/FireboltCasters/consys/wiki/Models-and-States), returns an evaluation report for this particular model instance. The image below sums up the general idea:

<img src="https://user-images.githubusercontent.com/37511270/127394574-fa100a65-ff55-4cb8-aeeb-ef54159161be.png" width="40%" heigth="40%" />

## System

In order to retain type safety, each system is instantiated for a particular model and state type (more about models and states [here](https://github.com/FireboltCasters/consys/wiki/Models-and-States)). Once instantiated, you can add your own constraints and functions to the system.

```typescript
// Let's define a simple user model
type User = {
    name: string,
    birthYear: number
};

// And a state for the current year
type State = {
    currentYear: number
};

// Instantiate a system for this particular model and state type
const system = ConstraintSystem<User, State>();
```

Now that we have a system instance, let's define our constraints and functions.

```typescript
// Check if this user is old enough for the selected movie
system.addConstraint({
    constraint: "ALWAYS: LEGAL_AGE($birthYear, #currentYear)",
    message: "$name is not old enough to watch this movie."
});

// Our function checks if the user is 18 or older
system.addFunction("LEGAL_AGE", (userBirthYear: number, currentYear: number) => {
    return (currentYear - userBirthYear) >= 18;
});
```

After that, we can start to create some model instances.

```typescript
// First, let's instantiate some models
let users: User[] = [
    {
        firstName: "Nils",
        birthYear: "1994"
    },
    {
        firstName: "Johann",
        birthYear: "1995"
    },
    {
        firstName: "Timmy",
        birthYear: "2011"
    }
];

// And the current year
let state: State = {
    currentYear: 2021
};
```

## Report

When evaluating a model and state, the system will generate reports containing information about each models' validity. Each report consists of the model and state instance that were checked, as well as the set of constraints which was used. Additionally, a report contains an array of evaluations, one for each constraint. An evaluation will show if the model and state satisfied the corresponding constraint, and if not, contain the previously defined message string.

```typescript
// Now, start evaluating
let reports: Report<User, State>[] = system.evaluate(users, state);

for (let report of reports) {

    // With one constraint, there can only be one evaluation
    let evaluation = report.evaluation[0];

    // We have one model that does not satisfy our constraint
    // "Timmy is not old enough to watch this movie."
    if (!evaluation.consistent) {
        console.log(evaluation.message);
    }
}
```