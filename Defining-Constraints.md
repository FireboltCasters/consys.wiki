# Introduction

In order to define your own constraints, there is a simple syntax that you can follow.
In its most general form, a constraint consists of two parts: An **_activation_** and an **_assertion_**. The activation defines when the constraint should be active, while the assertion defines how the model should be constrained. You could also just think of it as **_when_** and **_what_**. They are both separated by a colon:

```
<Activation>: <Assertion>
```

## Activation

There are two ways to define an activation:

| Activation             | Behavior                                               |
| :----------------------|:-------------------------------------------------------|
| ```ALWAYS```           | The constraint is always active                        |
| ```WHEN(<Condition>)```| The constraint is active if the inner condition is true|

Most of the time, you probably want to have the constraint to be always active, but in some cases, it might be useful to restrict a constraint to only be active under a certain condition. This could for example be an input form model, where the constraint checks if a field _lastname_ matches a certain regular expression, but only if another field _firstname_ is not empty. It would look something like this:

```
WHEN( NOT_EMPTY($firstname) ): MATCHES($lastname, '[a-zA-Z]') 
```

As of now, don't worry if some of those expressions seem unfamiliar, we will get to those later on. For now though, lets have a closer look at the assertion.

## Assertion

As mentioned above, the assertion is the _what_ part of a constraint. What condition should the model satisfy? Just like the activation, it can consist of comparisons, functions, model and state variables or constants. In the next section, we will see how these conditions look like.

## Condition

Conditions are the main part of a constraint. In general, they consist of the following elements:

| Element                | Description                                            |
| :----------------------|:-------------------------------------------------------|
| Model variable         | Access to a model value                                |
| State variable         | Access to a state value                                |
| Operator               | Operates on the values, for example ('+', '-', '&&',)  |
| Comparison             | Compares expressions, for example ('<', '==', '!=',)   |
| Function               | Operates on its arguments                              |
| Statement              | Operates on its arguments (only model and state)       |
| String constant        | A constant string                                      |
| Number constant        | A constant number, for example ('0.08', '25')          |