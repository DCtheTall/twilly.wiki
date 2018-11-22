# twilly

TODO description

---

# Flows

## `Flow`

A `Flow` is a linear collection of actions your app can
take after receiving a message.

### Constructor

The constructor of the `Flow` class takes no arguments. You can see an
example of an instance of a `Flow` object being created below:

```javascript
const flow = new Flow();
```

### Methods:

### `addAction(name, resolve)`

This method adds a new action to the Flow instance.

#### Arguments

- `name: string`<br>
The name of the action being added to the Flow.

- `resolve: (ctx: object, user: object) => Action`<br>
The second argument is a function that is executed during a user's
interaction with the app. It's return value determines what the
next action the app will take. The first argument of the function
is called the Flow's _context_. It is a plain object which provides
information about previous actions performed in the Flow. The second
argument is the user's information, which is provided by the
[`getUserContext`](#TODO link) hook provided to the `twilly` middleware.

#### Returns

`addAction` returns the instance of the `Flow` class
it was called on. This allows users to add actions
using method chaining.

#### Example usage

```javascript
const flow = new Flow();

flow.addAction('reply', (ctx, user) => new Reply(`Hello ${user.name}`));
```

### `addActions(...actions)`

---

## FlowSchema

---

# Actions

## Message

---

## Question

---

## Reply

---

## Trigger

---

# Express Middleware
