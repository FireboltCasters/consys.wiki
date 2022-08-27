# Syntax

To define constraints, there is a simple syntax that you can follow.
In its most general form, a constraint consists of two parts: An **_activation_** and an **_assertion_**. The activation defines when the constraint should be active, while the assertion defines how the model should be constrained. You could also just think of it as **_when_** and **_what_**. They are both separated by a colon:

```
<Activation>: <Assertion>
```

## Activation

There are three ways to define an activation:

| Activation             | Behavior                                               |
| :----------------------|:-------------------------------------------------------|
| ```ALWAYS```           | The constraint is always active                        |
| ```WHEN <Condition>```| The constraint is active if the inner condition is true|
| ```<Statement>```      | The constraint is active if the statement is true      |

Most of the time, you probably want the constraint to always be active, but in some cases, it might be useful to restrict a constraint to be active only under a certain condition. This could for example be an input form model, where the constraint checks if a field _lastname_ matches a certain regular expression, but only if another field _firstname_ is not empty. It would look something like this:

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
| Operator               | Operates on the values, for example ('+', '-', '&&')   |
| Comparison             | Compares expressions, for example ('<', '==', '!=')    |
| Function               | Operates on its arguments                              |
| Statement              | Operates on its arguments (only model and state)       |
| String constant        | A constant string, for example ('abcdef')              |
| Number constant        | A constant number, for example ('0.08', '25')          |

The individual purpose and usage of each element is explained below.

### Model variables

As the name suggests, this is used to access values from the model which is evaluated. The syntax is similar to the dot notation used for JavaScript/TypeScript objects. To indicate a model access, the field is prefixed with a $ sign. A single $ sign will be treated as the model instance itself.

```
$person.details.age
```

### State variables

The state is a special kind of model, which is used to encapsulate fields that do not necessarily belong to the evaluated model. A good example for an extra state model is when fields like the current time, the current locale, etc are used. Basically anywhere where the field can be shared across multiple model instances. State variables are defined exactly the same way as model variables, with the only difference being that they are prefixed with a # sign.

```
#system.currentTimeMillis
```

### Operator

Operators are used to, well... do operations. Here is a list of all supported operators:

| Operator                  | Description                                   |
| :-------------------------|:----------------------------------------------|
| ```+```                   | Addition                                      |
| ```-```                   | Subtraction                                   |
| ```*```                   | Multiplication                                |
| ```/```                   | Division                                      |
| ```%```                   | Modulus                                       |
| ```&&```                  | Logical AND                                   |
| ```AND```                 | Logical AND                                   |
| <code>&#124;&#124;</code> | Logical OR                                    |
| ```OR```                  | Logical OR                                    |
| ```!```                   | Logical NOT                                   |
| ```NOT```                 | Logical NOT                                   |
| ```(<Operation>)```       | Parentheses determine the order of operations |

An arbitrary number of operators may be chained together using expressions.

### Comparison

To compare different expressions, you can use comparisons. Again, here is a list of the supported comparators:

| Comparator                | Description                                   |
| :-------------------------|:----------------------------------------------|
| ```<```                   | Less                                          |
| ```<=```                  | Less or equal                                 |
| ```==```                  | Equal                                         |
| ```!=```                  | Not equal                                     |
| ```>=```                  | Greater or equal                              |
| ```>```                   | Greater                                       |

Just like operators, multiple comparators can be chained together to create an expression.

### Function

Functions are useful to encapsulate common operations. A function is defined by a name and its arguments, the syntax is as follows:

```
<Name>(<Argument0>, <Argument1>, ...)
```

So first the name, followed by an opening parenthesis, followed by comma separated arguments, followed by a closing parenthesis. It is recommended to define the name of a function in ```UPPER_CASE_SNAKE_CASE```. Typically, a function call will look something like this:

```
SOME_FUNCTION('someString', 0.42, $modelVar, #stateVar)
```

### Statement

A statement is just like a function, but it has predefined arguments: model and state. As a result of that, it can be used without any parentheses, like this:

```
SOME_STATEMENT
```

### String constant

To define a constant string, use single quotation marks as a prefix and suffix:

```
SOME_FUNCTION('This is a string')
```

### Number constant

Numbers can either be integers or floats:

```
ADD(0.69, 42)
```
# Code

A system can have an arbitrary number of constraints to be checked at once. To add a constraint to a system, you can use the system's ```addConstraint``` method, which accepts an object with a ```constraint``` and an optional ```message``` key. The constraint is what we have seen before, a string with the model restriction in the above syntax. Optionally, if you define a message as well, the message will be shown in the evaluation.

```typescript
// You can add it without a message
let withoutMessage = {
    constraint: "ALWAYS: $timeMinutes >= 0"
};

system.addConstraint(withoutMessage);

// Or with a custom message
let withMessage = {
    constraint: "ALWAYS: $timeMinutes < 60",
    message: "The current time in minutes is $timeMinutes, but it must be less than 60."
};

system.addConstraint(withMessage);
```

## Messages

Messages are special in a way, since they can contain expressions that are evaluated as well. To be more precise, you can include model and state variables, functions and statements in your message, and they will be replaced with the corresponding value at runtime. Each of these expressions must be separated by at least one character that is not part of the syntax. Here are some examples:

```typescript

// Valid
let msg1: string = "$timeMinutes remaining";

// Valid
let msg2: string = "Current time is $timeMinutes, increasing";

// Valid
let msg3: string = "Time:$timeMinutes!";

// Invalid, variables not separated
let msg4: string = "DoubleTime:$timeMinutes$timeMinutes!";

// Valid
let msg5: string = "DoubleTime:$timeMinutes,$timeMinutes!";
```
