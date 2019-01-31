# setState()

What is ``setState() `.  When requesting an update to ` state ` by way of ` setState `, React updates the DOM in a process called reconciliation.  In this way, React creates a new tree that has the reactive elements within the component and the updated state.  This happens by comparing the new tree to the previous tree and assessing how the component UI ought to change in response to the change in state.  Only parts necessary and relevant will be updated by React.

Summary example:
* We have a search component that displays a search term
* That search term is currently empty
* The user submits a search term
* That term is captured and stored by setState as a value
* Reconciliation takes place and React notices the change in value
* React instructs the search component to update the value and the search term is merged in
` // old
<div>
  <Search />
</div>

// new
<span>
  <Search />
</span> `

_Example from https://css-tricks.com/understanding-react-setstate/_

**Note:**  Never update state directly, always use ` setState `.

## You can also:
* pass a function or object to ` setState `.
* if updating state more than once, pass it a function.
* Access previous state using ` updater `.

