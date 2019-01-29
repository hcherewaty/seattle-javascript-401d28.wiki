# Overview

## Shallow Rendering API

* Useful for constraining testing to a component as a unit.  Also ensures that tests aren't indirectly asserting on the behavior of any of child components.

**Example:** 
_Example taken from https://airbnb.io/enzyme/docs/api/shallow.html_

`import { shallow } from 'enzyme';
import sinon from 'sinon';
import Foo from './Foo';

describe('<MyComponent />', () => {
  it('renders three <Foo /> components', () => {
    const wrapper = shallow(<MyComponent />);
    expect(wrapper.find(Foo)).to.have.lengthOf(3);
  });

  it('renders an `.icon-star`', () => {
    const wrapper = shallow(<MyComponent />);
    expect(wrapper.find('.icon-star')).to.have.lengthOf(1);
  });

  it('renders children when passed in', () => {
    const wrapper = shallow((
      <MyComponent>
        <div className="unique" />
      </MyComponent>
    ));
    expect(wrapper.contains(<div className="unique" />)).to.equal(true);
  });

  it('simulates click events', () => {
    const onButtonClick = sinon.spy();
    const wrapper = shallow(<Foo onButtonClick={onButtonClick} />);
    wrapper.find('button').simulate('click');
    expect(onButtonClick).to.have.property('callCount', 1);
  });
});`

## Static Rendering API

* The enzyme render function renders react components to static HTML while also analyzing its structure.

* render returns:  a wrapper (similar to mount and shallow renderers) that uses  Cheerio, a 3rd party library for HTML parsing and traversal.

**Example:**
_Example taken from https://airbnb.io/enzyme/docs/api/render.html_
`import React from 'react';
import { render } from 'enzyme';
import PropTypes from 'prop-types';

describe('<Foo />', () => {
  it('renders three `.foo-bar`s', () => {
    const wrapper = render(<Foo />);
    expect(wrapper.find('.foo-bar')).to.have.lengthOf(3);
  });

  it('rendered the title', () => {
    const wrapper = render(<Foo title="unique" />);
    expect(wrapper.text()).to.contain('unique');
  });

  it('can pass in context', () => {
    function SimpleComponent(props, context) {
      const { name } = context;
      return <div>{name}</div>;
    }
    SimpleComponent.contextTypes = {
      name: PropTypes.string,
    };

    const context = { name: 'foo' };
    const wrapper = render(<SimpleComponent />, { context });
    expect(wrapper.text()).to.equal('foo');
  });
});`

## Full Rendering API

* `mount(...)`
* Ideal for use when components may interact with DOM APIs or when the need arises to test components wrapped in higher order functions.
* Full DOM API must be available at global scope; meaning, it must be run in an environment that "looks like" a browser environment.
* Full rendering actually mounts the component to the DOM, unlike shallow and static; meaning, that tests can affect each other if they all use the DOM.
* Unmount can be used to avoid conflicts in testing.

**Example:**
_Example from https://airbnb.io/enzyme/docs/api/mount.html_

`import { mount } from 'enzyme';
import sinon from 'sinon';
import Foo from './Foo';

describe('<Foo />', () => {
  it('calls componentDidMount', () => {
    sinon.spy(Foo.prototype, 'componentDidMount');
    const wrapper = mount(<Foo />);
    expect(Foo.prototype.componentDidMount).to.have.property('callCount', 1);
  });

  it('allows us to set props', () => {
    const wrapper = mount(<Foo bar="baz" />);
    expect(wrapper.props().bar).to.equal('baz');
    wrapper.setProps({ bar: 'foo' });
    expect(wrapper.props().bar).to.equal('foo');
  });

  it('simulates click events', () => {
    const onButtonClick = sinon.spy();
    const wrapper = mount((
      <Foo onButtonClick={onButtonClick} />
    ));
    wrapper.find('button').simulate('click');
    expect(onButtonClick).to.have.property('callCount', 1);
  });
});`

## Snapshot Testing

* Useful when testing that UI does not change unexpectedly.
* Typical test case:  takes snapshot of mobile app rendering of UI component and then a comparison is made between the snapshot and reference snapshot of test.  
* Similar in React components:  tester renderer is used to generate a serialized value of the react tree.

**Example:**
_Example from https://jestjs.io/docs/en/snapshot-testing_

`import React from 'react';
import Link from '../Link.react';
import renderer from 'react-test-renderer';

it('renders correctly', () => {
  const tree = renderer
    .create(<Link page="http://www.facebook.com">Facebook</Link>)
    .toJSON();
  expect(tree).toMatchSnapshot();
});`

Jest snapshot: 
`exports[`renders correctly 1`] = `
<a
  className="normal"
  href="http://www.facebook.com"
  onMouseEnter={[Function]}
  onMouseLeave={[Function]}
>
  Facebook
</a>
`;`

Jest compares rendered output against snapshot.