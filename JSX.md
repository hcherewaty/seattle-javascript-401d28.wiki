# JSX:  
Syntax extension to JavaScript.  Ex:  `const element = <h1>Hello, world!</h1>;` . Though it may look like a template language, it isn't.  It actually has the full power of JavaScript behind it.  JSX is used in React to describe what the UI ought to look like.  

JSX is what produces `elements` in React and they can be rendered to the DOM.  

## JSX Basics
Because the logic required to render elements are so strongly coupled with UI logic (ie. handling events, state change, preparation of data to display).  

Instead, React combines markup and logic by _separating concerns_ with _loosely coupled_ units, which are called, "components".

Thought JSX is not a requirement of React, it is helpful to see when working with UI inside of JavaScript.

## Using JSX

`function formatName(user) {
  return user.firstName + ' ' + user.lastName;
}

const user = {
  firstName: 'Heather',
  lastName: 'Cherewaty',
};

const element = <h1>Hello, {formatName(user)}!</h1>;

ReactDOM.render(element, document.getElementById('root'));`

Valid JS expressions are wrapped inside curly braces in JSX.  Ex:  `formatName(user)` is written as `{formatUser(name)}`, to embed this JS function into an `<h1>` element.

**Tip:**  Splitting JSX onto multiple lines helps readability.  Also, wrapping it in parentheses helps to avoid automatic semicolon insertion.

JSX are expression, too; meaning, that when called, they become regular JS function calls and evaluate to JS objects.  So, JSX can be used inside if statement and for loops, can be assigned to variables, accept it as arguments, and return it from functions.

Example:  `function getGreeting(user) {
  if (user) {
    return <h1>Hello, {formatName(user)}!</h1>;
  }
  return <h1>Hello, Stranger.</h1>;
}`

## Attributes
* To specify a string literal as an attribute, use quotes.
* To embed a JS expression within in attribute, use curly braces.
* Do NOT put quotes around curly braces.
* React DOM uses camelCase instead of HTML attribute names, so class = className, tabindex = tabIndex.


