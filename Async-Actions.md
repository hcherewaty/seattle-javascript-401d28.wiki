# Actions

Two crucial moments in an API call:  When you make the call and when you receive data back from the API.  Each of which typically call for a change in application state.  To accomplish this, we can use dispatch normal actions to be processed by reducers synchronously.

Three different kinds of actions to dispatch:
* Inform the reducers that a request has begun.  Example:  You could toggle ` isFetching ` to signal the UI to show a spinner icon.
* Inform the reducers that a request was successfully finished.  Example:  A reducers might merge the new data into state and reset the ` isFetching ` from above.  So, the spinner would be hidden and the new data shown to the user.
* Inform the reducers that a request failed.
A reducer could handle this by resetting ` isFetching `.  Also, you could store and send the error message to the UI for displaying to the user.

For a more advanced tutorial in actions and Synchronous Action Creators, visit:  _https://redux.js.org/advanced/async-actions_
