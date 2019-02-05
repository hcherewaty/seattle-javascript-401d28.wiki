# Building forms in React

Because React is well, _reactive_, it offers a stateful and reactive way to build forms.  To help in building forms in React, the HTML form element works a bit differently than other DOM elements.  For instance, form data is handled by it's component rather than the DOM.  Typically, these elements are implemented using controlled components.  For example:

A container component might include:  STATE, ` this.handleSubmit() `, ` this.handleClearForm() `.  
"Dumb" Components might include:  ` <Input /> `, ` <Select /> `, ` <CheckBox /> `.

While the structure above is similar to a typical HTML form, it's different in that each input element is contained in it's own component.  The container component is responsible for maintaining state.  Because of this, callback functions are used to handle the form events and then using container's state for storing the form data.  Why do this?  Because:  The container will have better control over the form control elements and form data.

When an event is triggered, the callback function for it is triggered.  This includes change of form control values and form submission.  When this happens, the cb function pushes the form values into local state of the component.  This allows the data to be controlled by the component.  ` this.state.value ` represents the value displayed when using the value attribute of the form element.

Above describes controlled components, but what about uncontrolled components?  There is another technique for creating input forms with uncontrolled components.  Because form data is stored inside the DOM in this case, it will look more like a traditional HTML form.  For instance, ` input ` and ` textarea ` elements maintain their own state; updating when the input value changes.  Querying the DOM for the value of the input field can be accomplished by using a ref.  

Example on how Uncontrolled components work:
`  class NameForm extends Component {
  constructor(props) {
    super(props);
    this.handleSubmit = this.handleSubmit.bind(this);
  }

  handleSubmit(e) {
    alert('The value is: ' + this.input.value);
    e.preventDefault();
  }

  render() {
    return (
      <form onSubmit={this.handleSubmit}>
        <label>
          Name:
          <input type="text" ref={(input) => this.input = input} />
        </label>
        <input type="submit" value="Submit" />
      </form>
    );
  }
} `
_Example from:  https://www.codementor.io/blizzerand/building-forms-using-react-everything-you-need-to-know-iz3eyoq4y_

In the above example, ` <input> ` component is responsible for storing its state.  ` ref ` attribute creates a reference to the DOM node that is accessible; making it available to pull the value when needed (ie. if you're about to submit the form).

Though using uncontrolled components is an option in React, it is recommended to use controlled components over refs when implementing forms.    