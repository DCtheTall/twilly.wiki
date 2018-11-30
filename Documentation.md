# `twilly`

Below is documentation for all of the exposed API for the `twilly` Node.js library.
It is a thorough overview of each type of object that users need to build complex
SMS applications into an Express server application.

---

# Contents

1. [Actions](#actions)
2. [Flows](#flows)
3. [Express Middleware](#express-middleware)

---

# Actions

Actions are the basic building block of twilly SMS interactions.
They instruct twilly on how to communicate with Twilio and your user.
They are static objects which [Flow](#flows) objects use to instruct
twilly to send SMS messages using the Twilio API. So far, there are
four types of actions:

1. [`Reply`](#reply):<br>
Send a SMS reply to the number that sent a message to your Twilio number.

2. [`Message`](#message):<br>
Send a SMS message to one or more phone numbers from your Twilio number.

3. [`Question`](#question):<br>
Send a SMS message to the number that sent a message, and await their answer.

4. [`Trigger`](#trigger):<br>
Start other Flows that you defined in your twilly app. Flows are linear
sequences of actions which you can learn more about [below](#flows).

Each type of Flow is documented [below](#reply). Each Action that a Flow
executes leaves a record of what happened for later used called the Action's
_context_. The first argument of the function you pass to `addAction` or
`addActions` is called the Flow's context, a plain object containing the context
of each Action in that Flow.

## `Reply`

A `Reply` action is an object which instructs twilly to send an SMS message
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

### Context

A Reply's context is always the type given below:

```typescript
{
  body: string;
  createdAt: Date;
  actionName: string;
  flowName: string;
  messageSid: string;
  type: 'Reply';
}
```

---

## `Message`

A `Message` action is an object which instructs twilly to send an SMS message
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

### Context

A Message's context is always the type given below:

```typescript
{
  body: string;
  createdAt: Date;
  actionName: string;
  flowName: string;
  messageSid: string[];
  to: string[];
  type: 'Message';
}
```

---

## `Question`

A `Question` is an object which instructs twilly to send an SMS to
number that send a message to the application asking the person a question.

### Constructor

The most basic example of a twilly `Question` would be

```javascript
const { Flow, Question, Reply } = require('twilly');

const flow = new Flow();

flow.addActions(
  {
    name: 'question',
    resolve: () => new Question('What is your favorite color?'),
  },
  {
    name: 'reply',
    resolve: ctx => new Reply(`Your favorite color is ${ctx.question.answer}`),
  },
);
```

This creates a Flow starts with a question that asks what the user's favorite
color is. After it receives an answer, it will reply with an SMS message
containing the message the user sent as an answer.

### Options

The Question object's constructor also takes an optional plain object as a second
argument. The different options are given below:

#### `options.choices`

This option is an array of callbacks used for evaluating a user's answer to a multiple
choice Question (`Question.Types.MultipleChoice`). Each callback should take a single
string argument and should return a boolean, like the callback for the
[`options.validateAnswer`](#options.validateAnswer) parameter. A multiple choice question
must have a choices array with at least 2 callbacks, otherwise the Question will throw a
`TypeError` during the interaction. If the Question is a text Question (`Question.Types.Text`),
and a `option.choices` parameter is provided, the Question will also throw a `TypeError`
during the interaction. When a user sends an answer, each function will be called with the
body of the message. If _exactly one_ of the functions returns `true` or a truthy value, then
the answer of the multiple choice Question is recorded and the Flow continues. Otherwise the
answer is considered invalid. The number of retries a user has to answer a question before they
fail is specified in the [`options.maxTries`](#option.maxTries) parameter.

#### `options.continueOnFailure = defaultOptions.continueOnFailure`

This option is a boolean which determines if the Flow should continue if the Question is failed.
By default, this parameter is `false`. If the parameter is `true` or a truthy object and the
Question is failed, the Question's context's `wasFailed` key will be `true` and its `wasAnswered`
key will be `false`.

#### `options.failedToAnswerResponse = defaultOptions.failedToAnswerResponse`

This option is a string which twilly will send as an SMS message to the user if the user sends an
invalid answer and the Question is failed. By default the string is
`'Sorry, I do not understand your answer.'` If the object provided is not a non-empty string,
the Question will throw a `TypeError` during the interaction.

#### `options.invalidAnswerResponse = defaultOptions.invalidAnswerResponse`

This option is a string which twilly will send as an SMS message to the user if the user sends
an invalid answer and the Question is not yet failed. By default the string is
`'Hmm. I didn\'t quite understand your answer. Please try again.'` After sending this message,
twilly will also send the Question's body again. If the object provided is a not a non-empty string,
the Question will throw a `TypeError` during the interaction.

#### `options.maxRetries = defaultOptions.maxRetries`

This option is a number which indicates the maximum number of retries a user has to answer
a Question before the Question is failed. The number should be an integer but otherwise will
be rounded to the nearest integer using `Math.round`. By default, the number of retries is 1.
If the object provided is not a number, or the number is less than 0 or greater than 10, the
Question will throw a `TypeError` during the interaction.

#### `options.type`

This option indicates where the question is a text question (`Question.Types.Text`)
and multiple choice (`Question.Types.MultipleChoice`). A text question can accept any
answer from the user by default or any answer that passes
[`options.validateAnswer`](#options.validateAnswer). A text Question's context's
`answer` key is the body of the message the user sent. Alternatively, a multiple choices
question requires the [`option.choices`](#option.choices) parameter be given
(otherwise the Question will throw a `TypeError` during an interaction).
A multiple choices question accepts an answer from the user that causes exactly one
of the callbacks in `option.choices` to return `true`. A multiple choice Question's
context's `answer` key is the index of the callback that returned `true` in `option.choices`.

#### `options.validateAnswer`

This option is a callback function which determines if the answer a user sends to a text
Question (`Question.Types.Text`) is valid. It takes a single string argument and should
return a boolean. It will be called with a user's attempt to answer the question. If the
Question is a multiple choice question (`Question.Types.MultipleChoice`), then the Question
will throw a `TypeError` during the interaction. If the callback returns `true` or a truthy
object, the question will be recorded as answered and the Flow will continue. If the callback
returns `false` or a falsey value then the answer is considered invalid. The number
of retries a user has to answer a question before they fail is specified in the
[`options.maxTries`](#option.maxTries) parameter.

### Example usage

#### Text Question

```javascript
const { Flow, Question, Reply } = require('twilly');

const flow = new Flow();
const intRegExp = new RegExp('\\d+');

flow.addActions(
  {
    name: 'question',
    resolve: () =>
      new Question('How old are you?', {
        type: Question.Types.Text, // this is set implicitly by default
        validateAnswer: answer => intRegExp.test(answer),
        invalidAnswerResponse: 'Sorry, I do not understand your answer. '
                               + 'Please send your age as a number.',
      }),
  },
  {
    name: 'canVote',
    resolve: ctx => {
      const [age] = ctx.question.answer.match(intRegExp);
      if (age >= 18) {
        return new Reply('You are old enough to vote in the United States.');
      }
      return new Reply('You are too young to vote in the United States.');
    },
  },
);
```

#### Multiple Choice Question

```javascript
const { Flow, Question, Reply } = require('twilly');

const flow = new Flow();

flow.addActions(
  {
    name: 'question',
    resolve: () =>
      new Question('What is your favorite primary color?', {
        type: Question.Types.MultipleChoice,
        choices: [
          answer => answer.toLowerCase().includes('red'),
          answer => answer.toLowerCase().includes('blue'),
          answer => answer.toLowerCase().includes('yellow'),
        ],
        continueOnFailure: true,
      });
  },
  {
    name: 'reply',
    resolve: ctx => {
      if (ctx.question.wasFailed) {
        return new Reply('I do not know what your favorite color is :(')
      }
      const colors = ['red', 'blue', 'yellow'];
      return new Reply(`Your favorite color is ${colors[ctx.question.answer]}`);
    },
  },
);
```

### Context

A Question's context is always the type given below:

```typescript
{
  actionName: string;
  answer: string | number;
  attempts: string[];
  body: string;
  createdAt: Date;
  flowName: string;
  messageSid: string[];
  questionType: 'multipleChoice' | 'text';
  type: 'Question';
  wasAnswered: boolean;
  wasFailed: boolean;
}
```

---

## Trigger

A `Trigger` is an object which instructs twilly to start a new Flow. Trigger objects
allow arbitrary branching within your twilly interaction graph and allow you to define
complex interactions modularly. You specify which Flow you want a Trigger to start by
providing the key where the Flow is stored in the schema in the Trigger's constructor.
If the Flow is nested in

If a Trigger receives an object that is not a non-empty string then it will throw a `TypeError`
during the interaction. If you use a Trigger action without defining a [`FlowSchema`](#flowschema)
defined, twilly will throw an `Error`.

### Example usage

```javascript
const {
  Flow,
  FlowSchema,
  Reply,
  Question,
  Trigger,
  twilly,
} = require('twilly');
const express = require('express');

const root = new Flow();
const favoriteColor = new Flow();
const goodbye = new Flow();
const app = express();

root.addActions(
  {
    name: 'greeting',
    resolve: (ctx, user) => new Reply(`Hello there, ${user.name}!`),
  },
  {
    name: 'trigger',
    resolve: () => new Trigger('questions.favoriteColor'),
  },
);

favoriteColor.addActions(
  {
    name: 'question',
    resolve: () => new Question('What is your favorite color?'),
  },
  {
    name: 'reply',
    resolve: ctx =>
      new Reply(`Your favorite color is ${ctx.question.answer}`),
  },
  {
    name: 'trigger',
    resolve: () => new Trigger('goodbye'),
  },
);

goodbye.addAction('farewell', () => new Reply('Goodbye!'));

app.use('/twilly', twilly({
  accountSid: TWILIO_ACCOUNT_SID,
  authToken: TWILIO_AUTH_TOKEN,
  messagingServiceSid: TWILIO_MESSAGE_SERVICE_ID,
  root,
  schema: new FlowSchema({
    goodbye,
    questions: new FlowSchema({ favoriteColor }),
  }),
}));
```

### Context

A Trigger's context is always the type given below:

```typescript
{
  createdAt: Date;
  actionName: string;
  flowName: string;
  triggerFlowName: string;
  type: 'Trigger';
}
```

---

# Flows

## Contents

1. [`Flow`](#flow)
2. [`FlowSchema`](#flowschema)

---

## `Flow`

A `Flow` is a linear collection of actions your app can
take after receiving a message. Using the `Trigger` action,
you can initiate other Flows from within each other, allowing
you to define your interactions as a graph of linear Flows
in your code.

### Constructor

The constructor of the `Flow` class takes no arguments. You can see an
example of an instance of a `Flow` object being created below:

```javascript
const { Flow } = require('twilly');

const flow = new Flow();
```

### Methods:

#### `addAction(name, resolve)`

This method appends a new action to the Flow instance.

##### Arguments

###### `name: string`

The name of the action being added to the Flow. This argument
must be a non-empty string or else the Flow instance will
throw a `TypeError`. Each action in one Flow must have a unique name.

###### `resolve: (ctx: object, user: object) => Action`

The second argument is a function that is executed during a user's
interaction with the app. It's return value determines what the
next action the app will take. The first argument of the function
is called the Flow's _context_. It is a plain object which provides
the Flow's previous Actions' contexts. The second argument is the user's
data, which is provided by the [`getUserContext`](#getusercontext)
hook provided to the `twilly` middleware. If this argument is not a function,
the Flow instance will throw a `TypeError`. If the function does not return
an instance of the actions specified above, the interaction will terminate.

##### Returns

`addAction` returns the instance of the Flow class
it was called with. This allows users to add actions
using method chaining.

##### Example usage

```javascript
const { Flow, Reply } = require('twilly');

const flow = new Flow();

flow.addAction('reply', (ctx, user) => new Reply(`Hello ${user.name}`));
```

#### `addActions(...actions)`

This method allows you to concisely append multiple actions to a Flow.

##### Arguments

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

## `FlowSchema`

The `FlowSchema` object allows you to define multiple Flows for your customer
interactions in a way that is easily extensible. It is a static object whose
constructor takes a plain object whose values are either instances of the `Flow`
or `FlowSchema` classes, otherwise it'll throw a `TypeError`.

You define your twilly interaction schema by providing the `schema` parameter
to the [`twilly`](#express-middleware) Express middleware function.

### Example usage

```javascript
const {
  Flow,
  FlowSchema,
  Reply,
  Trigger,
  Question,
} = require('twilly');
const express = require('express');

const greeting = new Flow();
const favoriteColor = new Flow();
const app = express();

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

app.use('/twilly', twilly({
  accountSid: TWILIO_ACCOUNT_SID,
  authToken: TWILIO_AUTH_TOKEN,
  messagingServiceSid: TWILIO_MESSAGE_SERVICE_ID,
  root: new Flow().addAction('start', () => new Trigger('greeting')),
  schema,
}));
```

---

# Express Middleware

The module exports an Express middleware function, `twilly`, which allows you
to add your twilly interactions to your Express web application. The function
takes a single plain object as an argument and returns an instance of the Express
`Router` object. This router has middleware for setting and reading Twilio SMS
cookies and a route handler for the webhook that Twilio sends a POST request to
when one of your messaging service receives an SMS message. The structure of the
plain object that the function expects is

```typescript
{
  accountSid: string;
  authToken: string;
  messagingServiceSid: string;

  root: Flow;
  schema?: FlowSchema;

  cookieKey?: string;
  cookieSecret?: string;

  getUserContext?: (from: string) => any;
  onCatchError?: (ctx: InteractionContext, user: any, err: Error) => any;
  onInteractionEnd?: (ctx: InteractionContext, user: any) => any;
  onMessage?: (ctx: InteractionContext, user: any, messageBody: string) => any;

  sendOnExit?: string;
  testForExit?: (body: string) => (boolean | Promise<boolean>);
}
```

---

## Contents

1. [Twilio Credentials](#twilio-credentials)
2. [Root Flow and Flow Schema](#root-flow-and-flow-schema)
3. [Cookie Key and Secret](#cookie-key-and-secret)
4. [Hooks](#hooks)

---

## Twilio Credentials

The `accountSid`, `authToken`, and `messagingServiceSid` are 3 keys that twilly expects
in the plain object argument that provide the credentials for your Twilio account and
messaging service. Since these are required to use Twilio's API methods, twilio's Node
client will throw Errors.

---

## Root Flow and Flow Schema

The `root` key provides twilly with the Flow to use first when a user sends an SMS message
and starts a new interaction with your application. This key is required, and it is required to
be an instance of the `Flow` object. Otherwise, twilly will throw a `TypeError` when the app starts
(since omitting this key  will implicitly pass `undefined` to twilly).

The `schema` key provides twilly with the other Flows to use for user interactions. Each Flow
can be started using a [Trigger][#trigger] with the key that the Flow is stored in the FlowSchema,
for example:

```javascript
const { Flow, FlowSchema, twilly } = require('twilly');
const express = require ('express');

const app = express();
const schema = new FlowSchema({
  foo: new Flow().addAction('reply', () => new Reply('Hello world!')), // this Flow's name will be "foo"
});

app.use('/twilly', twilly({
  accountSid: TWILIO_ACCOUNT_SID,
  authToken: TWILIO_AUTH_TOKEN,
  messagingServiceSid: TWILIO_MESSAGE_SERVICE_ID,
  root: new Flow().addAction('start', () => new Trigger('foo')),
  schema,
}));
```

If the Flow is in nested FlowSchemas, then the name of the Flow is each key each FlowSchema is stored
in followed by a `.`, for example:

```javascript
const { Flow, FlowSchema, twilly } = require('twilly');
const express = require ('express');

const app = express();
const schema = new FlowSchema({
  foo: new FlowSchema({
    bar: new FlowSchema({
      baz: new Flow().addAction( // this Flow's name will be "foo.bar.baz"
        'reply',
        () => new Reply('Hello world!'),
      ),
    }),
  }),
});

app.use('/twilly', twilly({
  accountSid: TWILIO_ACCOUNT_SID,
  authToken: TWILIO_AUTH_TOKEN,
  messagingServiceSid: TWILIO_MESSAGE_SERVICE_ID,
  root: new Flow().addAction('start', () => new Trigger('foo.bar.baz')),
  schema,
}));
```

---

## Cookie Key and Secret

Twilio's API stores session cookies by the "From" and "To" phone numbers, making them
an ideal way of keeping track of interaction state. The cookie is read and set using the
[`cookie-parser`](https://www.npmjs.com/package/cookie-parser). It is saved at the key given
by the optional `cookieKey` key in the plain object argument to the twilly middleware.
The key is encrypted using the optional `cookieSecret` key. If the `cookieKey` or `cookieSecret`
keys are not provided, they are generated using the SHA256 algorithm from your Twilio credentials.

---

## Hooks

`twilly` middleware also takes optional parameters which are executed at different times during
a user's interactions.

If you provide an object to any hook parameter that is not a function, twilly will throw a `TypeError`
when your application starts.

---

### Contents

1. [`getUserContext`](#getusercontext)
2. [`onCatchError`](#oncatcherror)
3. [`onInteractionEnd`](#oninteractionend)
4. [`onMessage`](#onmessage)

---

### `getUserContext`

The `getUserContext` hook is a function that executes whenever a user sends an SMS message to
your application. It is a function which takes a single string argument, the number that sent
the SMS message, and can return any type of object, including a Promise. If the `getUserContext`
parameter is not provided, twilly will use `null` by default.

The object this function returns (or the resolved value if it returns a Promise) is passed as
the second argument to the functions that resolve each Action in the interaction. It is also
passed as an argument to several of the other hooks below.

#### Example usage

```javascript
const { Flow, Reply, twilly } = require('twilly');
const express = require('express');

const app = express();
const root = new Flow();

root.addAction(
  'greeting',
  (ctx, user) => new Reply(`Hello, ${user.name}!`), // will send "Hello, Bob Dylan!"
);

app.use('/twilly', twilly({
  accountSid: TWILIO_ACCOUNT_SID,
  authToken: TWILIO_AUTH_TOKEN,
  messagingServiceSid: TWILIO_MESSAGE_SERVICE_ID,
  root,
  getUserContext: from => // from is the user's number as a string, allows you to fetch data from your db
    Promise.resolve({ name: 'Bob Dylan' }),
}));
```

---

### `onCatchError`

The `onCatchError` hook executes whenever twilly encounters an error during an interaction. The function
should take 3 arguments:

1. `interactionContext`<br>
An array of Action context objects which are sorted in the order they were performed during the
interaction. Each Action context also has an additional `flowName` key which stores the name of
the Flow the Action was a part of.

2. `userContext`<br>
The object returned by the `getUserContext` hook (or the resolved value if it returns a Promise). If
no `getUserContext` hook is provided or `getUserContext` is what threw the error, this will be `null`.

3. `error`<br>
The `Error` that was thrown during the interaction.

If the `onCatchError` hook returns an instance of a [Reply](#reply) object, then it will send the
message to the user when an error occurs during the interaction.

Unlike other hooks, if this hook throws an Error while executing, the twilly middleware will throw
an Error. This means that you must include explicit error handling in your `onCatchError` hook if
there are any potential points of failure in the function you provide.

#### Example usage

```javascript
const { Flow, Reply, twilly } = require('twilly');
const express = require('express');

const app = express();
const root = new Flow();

root.addAction('example', () => { throw new Error('Something breaks'); });

app.use('/twilly', twilly({
  accountSid: TWILIO_ACCOUNT_SID,
  authToken: TWILIO_AUTH_TOKEN,
  messagingServiceSid: TWILIO_MESSAGE_SERVICE_ID,
  root,
  getUserContext: from =>
    Promise.resolve({ name: 'Bob Dylan' }),
  onCatchError: (ctx, user, err) => {
    // ctx is an array of the Action contexts, for a new interaction this is an empty array
    // err is the error that was thrown above

    // this will send "Sorry, Bob Dylan, something went wrong :("
    // when someone sends an SMS message to the app
    return new Reply(`Sorry, ${user.name}, something went wrong :(`);
  },
}));
```

---

### `onInteractionEnd`

The `onInteractionEnd` hook is called whenever a user's interaction with your application ends. It is called
when your Flow's Action resolver returns an object that is not an Action instance, a Flow performs its
final Action without a Trigger starting another Flow, or the user
[exits the interaction](#exiting-an-interaction). This provides an opportunity for your application to record
when users finish interacting with your app and what Actions were performed during the interaction.
If the hook returns an instance of the Message object, twilly will send the Message body to the numbers you
specify. The function should have 2 arguments:

1. `interactionContext`<br>
An array of Action context objects which are sorted in the order they were performed during the
interaction.

2. `userContext`<br>
The object returned by the `getUserContext` hook (or the resolved value if it returns a Promise). If
no `getUserContext` hook is provided this will be `null`.

Unlike the [`getUserContext`](#getusercontext) hook, if this hook throws an Error, it will not affect the
interaction with the user. If an `onCatchError` hook is provided it will be called independently. If `onCatchError` returns a Reply, it will not be sent to the user if `onInteractionEnd` throws an Error.

### `onMessage`

The `onMessage` hook is called whenever a user sends a message to the application. If the hook returns
an instance of the Message object, twilly will send the Message body to the numbers you specify. For
instance this could be used to notify business staff that a customer has reached out to a service number.
The function should have 3 arguments:

1. `interactionContext`<br>
An array of Action context objects which are sorted in the order they were performed during the
interaction.

2. `userContext`<br>
The object returned by the `getUserContext` hook (or the resolved value if it returns a Promise). If
no `getUserContext` hook is provided this will be `null`.

3. `body`<br>
The body of the incoming SMS message (a string) that the user sent.

Like the [`onInteractionEnd`](#oninteractionend) hook, if this hook throws an Error, it will not affect the
interaction with the user. If an `onCatchError` hook is provided it will be called independently.
If `onCatchError` returns a Reply, it will not be sent to the user if `onInteractionEnd` throws an Error.

---

## Exiting an Interaction

`twilly` allows users to exit an interaction at any time even if a Flow has not been completed. This
allows users to opt out of interactions and can also be useful for testing your own applications.
By default, twilly listens for the word "exit" in incoming SMS messages and sends "Goodbye." as a final
message before ending the interaction and calling the [`onInteractionEnd`](#oninteractionend) hook.

It is possible with the `sendOnExit` and `testForExit` parameters to specify what message twilly sends
when a user opts to exit an interaction and what twilly should listen for to determine if a user has
opted to exit the interaction.

---

### `sendOnExit`

The `sendOnExit` parameter tells the twilly middleware what it should send to a user if they decide
to exit an interaction early (i.e. when the user sends a message that causes the `testForExit` parameter
to return `true`). By default, twilly sends "Goodbye."

If twilly receives a `sendForExit` parameter that is not a non-empty string then twilly will throw a
`TypeError` when your application starts.

---

### `testForExit`

The `testForExit` parameter is a function that you can provide to twilly to specify what message content
indicates that a user is choosing to exit an interaction. By default, this is a function which uses a
case-insensitive regular expression to test a string for the presence of the text "exit" (the exact default
regular expression is `/(\b)(exit)(\b)/i`).
