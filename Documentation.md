# twilly

TODO description

---

# Actions

Actions are the basic building block of twilly SMS interactions.
They instruct twilly on how to communicate with Twilio and your user.
So far, there are four types of actions:

1. `Reply`:<br>
Send a SMS reply to the number that sent a message to your Twilio number.

2. `Message`:<br>
Send a SMS message to one or more phone numbers from your Twilio number.

3. `Question`:<br>
Send a SMS message to the number that sent a message, and await their answer.

4. `Trigger`:<br>
Start other Flows that you defined in your twilly app. Flows are linear sequences
of actions which you can learn more about [below](#flows).

Each type of Flow is documented below:

## `Reply`

A `Reply` action is a static object which instructs twilly to send an SMS message
to the phone number that sent a message to your application.

### Example usage

```javascript
const { Flow, Reply } = require('twilly');

const flow = new Flow();

// This Flow will send 'Hello world!' back to the number that sends an SMS to the app
flow.addAction('reply', () => new Reply('Hello world!'));
```

The first argument of the `Reply` constructor must be a non-empty string
or else it will throw a `TypeError` during the interaction.

---

## `Message`

A `Message` action is a static object which instructs twilly to send an SMS message
to one or more phone numbers using your Twilio number.

### Example usage

```javascript
const { Flow, Message } = require('twilly');

const flow = new Flow();

// This Flow will send the message 'Hello world!' to +12025550103
flow.addAction(
  'message1',
  () => new Message('+12025550103', 'Hello world!'),
);

// This Flow will also send the message 'Hello world!' to both +12025550101 and +12025550133
flow.addAction(
  'message2',
  () => new Message(['+12025550101', '+12025550133'], 'Hello world!'),
);
```

The first argument of the `Message` constructor must be a non-empty string
or an array of non-empty strings or else it will throw a `TypeError` during
the interaction. The second argument must be a non-empty string.

---

## Question

---

## Trigger

---

# Flows

A `Flow` is a linear collection of actions your app can
take after receiving a message. Using the `Trigger` action,
you can initiate other Flows from within each other, allowing
you to define your interactions as a graph of linear Flows
in your code.

## `Flow`

### Constructor

The constructor of the `Flow` class takes no arguments. You can see an
example of an instance of a `Flow` object being created below:

```javascript
const { Flow } = require('twilly');

const flow = new Flow();
```

### Methods:

### `addAction(name, resolve)`

This method appends a new action to the Flow instance.

#### Arguments

- `name: string`<br>
The name of the action being added to the Flow. This argument
must be a non-empty string or else the Flow instance will
throw a `TypeError`. Each action in one Flow must have a unique name.

- `resolve: (ctx: object, user: object) => Action`<br>
The second argument is a function that is executed during a user's
interaction with the app. It's return value determines what the
next action the app will take. The first argument of the function
is called the Flow's _context_. It is a plain object which provides
information about previous actions performed in the Flow. The second
argument is the user's information, which is provided by the
[`getUserContext`](#TODO link) hook provided to the `twilly` middleware.
If this argument is not a function, the Flow instance will throw a
`TypeError`. If the function does not return an instance of the actions
specified above, the interaction will terminate.

#### Returns

`addAction` returns the instance of the Flow class
it was called with. This allows users to add actions
using method chaining.

#### Example usage

```javascript
const { Flow, Reply } = require('twilly');

const flow = new Flow();

flow.addAction('reply', (ctx, user) => new Reply(`Hello ${user.name}`));
```

### `addActions(...actions)`

This method allows you to concisely append multiple actions to a Flow.

#### Arguments

`addActions` can take either a series of plain objects or an array
of plain objects as arguments. Each of the plain objects must be
the following structure:

```typescript
{
  name: string,
  resolve: (ctx: any, user: any) => Action,
}
```

where the `name` property is a non-empty string and the `resolve`
property is a function of the same form as the 2nd argument to
[`addAction`](#addAction(name,-resolve)).

If the arguments to `addActions` are not one of these plain objects
or an array of these objects, the Flow instance will throw a `TypeError`.

#### Returns

`addActions` returns the instance of the Flow class
it was called with. This allows users to add actions
using method chaining.

#### Example usage

```javascript
const { Flow, Reply, Question } = require('twilly');

const flow = new Flow();

flow.addActions(
  { name: 'greeting', resolve: (ctx, user) => new Reply(`Hello ${user.name}`) },
  { name: 'reply', resolve: () => new Question('How are you today?') },
);
```

---

## FlowSchema

The `FlowSchema` object allows you to define multiple Flows for your customer
interactions in a way that is easily extensible. It is a static object whose
constructor takes a plain object whose values are either instances of the `Flow`
or `FlowSchema` classes, otherwise it'll throw a `TypeError`.

#### Example usage

```javascript
const { Flow, FlowSchema, Reply, Trigger, Question } = require('twilly');

const greeting = new Flow();
const favoriteColor = new Flow();

greeting.addActions([
  { name: 'reply', resolve: (ctx, user) => new Reply(`Hello ${user.name}`) },
  { name: 'triggerQuestion', resolve: () => new Trigger('questions.favoriteColor') },
]);

favoriteColor.addActions([
  { name: 'question', resolve: () => new Question('What is your favorite color?') },
  {
    name: 'reply',
    resolve: ctx => new Reply(`Your favorite color is ${ctx.question.answer}`),
  },
]);

const schema = new FlowSchema({
  greeting,
  questions: new FlowSchema({
    favoriteColor,
  }),
});
```
---

# Express Middleware

## Twilio Credentials

## Flows

## Hooks
