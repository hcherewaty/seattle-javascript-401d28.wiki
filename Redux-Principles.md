# Three Basic Redux Principles

1.  One application state object managed by one store.  Ex:  I have a message system where I send out my daily status.  My state is reflected in my ` message ` and can be updated daily, or any number of times, with ` UPDATE_STATUS `.  In order to do so, the state of ` message ` must be changed, but before that happens, the current state must be located somewhere so that it can be managed, this place is called a ` store ` in redux.

2.  The only way to change the state is to emit action, an object describing what happened. Ex:  
` {
     type:  "UPDATE_STATUS",
     message: "Dogs are awesome!"
} `

3.  To specify how the state tree is transformed by actions, you write pure reducers.  Ex.  When dispatching your action to ` UPDATE_STATUS `, you must give it to the reducer who will in turn act as an intermediary between you and the redux ` store `.  In this example, your state is ` message `.  So the reducer will return your new state of ` message `.  If it said, "Cats are awesome!" previously, the new state would now be "Dogs are awesome!"

