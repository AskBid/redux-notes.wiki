### [Not always better to use redux - State vs Store](https://github.com/learn-co-curriculum/react-components-events-actions-and-stores) 

When architecting a user interface, try to use local state and parent props first.
While it is possible to connect any component to our store, one pattern is to only connect **Container components**. Since they are primarily concerned managing state and actions that mutate the state of an app, they tend to be a good place to connect to the store.
**Presentational components** are modular, reusable (and typically small) components that are concerned with "how stuff looks". In this pattern, they are not typically connected to a store. They only receive props and display them.
The benefit of separating presentational components from any Redux specific code is that it makes them highly reusable. They're just React components, after all.

This is only a suggested pattern. Deciding whether or not something should be a container or presentational component is not a definitive decision. Making presentational components stateful by wiring them up to a store is usually quite easy and gets rid of a lot of indirection. For example passing down a lot of different props 5 levels deep is much more error prone than simply connecting the "leaf" component to the store.

It also means we don't need to re-render all the components in between the presentational leaf component that is due to be rendered and the intermediate components that simply pass down the state via props from the container component.

### [React Form and Arrow Func instead of Class Func](https://github.com/learn-co-curriculum/redux-forms-codealong-online-web-sp-000)
```js
import React, { Component } from 'react';
import { connect } from 'react-redux';

class CreateTodo extends Component {
  state = {
    text: ''
  };

  handleChange = event => {
    this.setState({
      text: event.target.value
    });
  };

  handleSubmit = event => {
    event.preventDefault();
    this.props.addTodo(this.state);
  };

  render() {
    return (
      <div>
        <form onSubmit={event => this.handleSubmit(event)}>
          <p>
            <label>add todo</label>
              <input
                type="text"
                onChange={event => this.handleChange(event)}
                value={this.state.text}
              />
          </p>
          <input type="submit" />
        </form>
      </div>
    );
  }
}

const mapDispatchToProps = dispatch => {
  return {
    addTodo: formData => dispatch({ type: 'ADD_TODO', payload: formData })
  };
};

export default connect(
  null,
  mapDispatchToProps
)(CreateTodo);
```

or simpler [alternative](https://github.com/learn-co-curriculum/redux-forms-codealong-online-web-sp-000#alternate-export-statement)

```js
// ./src/reducers/manageTodo.js

export default function manageTodo(state = {
  todos: [],
}, action) {
  switch (action.type) {
    case 'ADD_TODO':

      console.log({ todos: state.todos.concat(action.payload.text) });

      return { todos: state.todos.concat(action.payload.text) };

    default:
      return state;
  }
}
```