## Component Lifecycle
This important, and essential concept, details the life of a component - creation, do some stuff, then are finished.

Example Diagram can be found here:
http://projects.wojtekmaj.pl/react-lifecycle-methods-diagram/

* Render phase: Pure, no side effects.  Possible to pause, abort, or restart by React.
* Pre-commit phase:  Ability to read DOM.
* Commit phase:  Ability to work with DOM, run side effects, and schedule updates.

Mounting --> Updating (stays in updating until removed from the virtual DOM) --> Unmounting (removal from DOM)

Lifecycle methods:  methods that allow for the running of code at specific points in the component's life or in response to change within the component lifecycle.

### Mounting

* ` Constructor ` method - typically where the state of a component is initialized.
* ` getDerivedStateFromProps ` - gets state from props.
* ` render ` - returns your JSX; React then does the mounting onto the DOM.
* ` componentDidMount ` - where any asynchronous calls to databases are made or to directly manipulate the DOM.

### Updating

Triggered when state or props change.  

* ` getDerivedFromStateFromProps ` is called, but without constructor.
* `shouldComponentUpdate ` - method to run when comparing old props or state with new versions.  True or false returned determine whether or not the component needs to re-render.
In case of false, the component does not update and update cycle ends.  If true, React will re-render the component and another snapshot runs after: ` getSnapshotBeforeUpdate `.  
* ` componentDidUpdate ` - used for making async calls or DOM manipulation.

### Unmounting

* Last stage of the component lifecycle.
* ` componentWillUnmount ` - runs to remove a component from DOM, right before it's removed.  Note:  use this to clean up any open connections; ie. WebSockets or intervals.

