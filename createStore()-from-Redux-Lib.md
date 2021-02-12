From now on, we will import our `createStore()` method from the official Redux library. Because is code that is common for any app.
to install Redux into a React application, you need to install two packages, `redux` and `react-redux`:
```
npm install redux && npm install react-redux
``` 
To avoid the need to pass `store` down to every componenet as `prop`, we include the `Provider`, so to access our Redux store and/or dispatch actions from any component we want, regardless of where it is on the component tree.

```js
// ./src/index.js

import React from 'react';
import ReactDOM from 'react-dom';
import { createStore } from 'redux';
import { Provider } from 'react-redux'; /* code change */
import shoppingListItemReducer from './reducers/shoppingListItemReducer.js';
import App from './App';
import './index.css';

const store = createStore(shoppingListItemReducer);

// code change - added Provider to wrap around App
ReactDOM.render(
  <Provider store={store}>
    <App />
  </Provider> /* code change */,
  document.getElementById('root')
);



// ./src/reducers/shoppingListItemReducer.js

export default function shoppingListItemReducer(state = {items: []}, action) {
  switch (action.type) {
    case 'INCREASE_COUNT':
      return {
        //updates the state
        ...state,
        items: state.items.concat(state.items.length + 1)
      }

    default:
      //runs the first time
      return state;
  }
}
```
Notice that `shoppingListItemReducer` is not a component, but we created a file exclusively for the reducer.

To gain access to the store somewhere in our app, we use a second function provided by react-redux, connect.
We are able to take data from our Redux store and map them to a component's `props`. 
```js
// ./src/App.js

import React, { Component } from 'react';
import { connect } from 'react-redux';
import './App.css';

class App extends Component {
  handleOnClick = event => {
    this.props.increaseCount();
  };

  render() {
    return (
      <div className="App">
        <button onClick={this.handleOnClick}>Click</button>
        <p>{this.props.items.length}</p>
      </div>
    );
  }
}

const mapStateToProps = state => {
  return {
    items: state.items
  };
};

const mapDispatchToProps = dispatch => {
  return {
    increaseCount: () => dispatch({ type: 'INCREASE_COUNT' })
  };
};

export default connect(mapStateToProps, mapDispatchToProps)(App);
```
`increaseCount` is actually being provided by the new function below our `App` component: `mapDispatchToProps`.

### `connect()`
Using the `<Provider>` component provided by the React Redux library, we gave our components the ability to be connected to the store. However, we don't want every component re-rendering in response to every change in the state. So the React Redux library requires us to specify which changes to the store's state should prompt a re-render of the application. We will specify this with the `connect()` function.
#### [`mapStateToProps`](https://github.com/AskBid/map-state-to-props-readme-online-web-sp-000)
```js
const mapStateToProps = (state) => {
  return { items: state.items };
};

export default connect(mapStateToProps)(App);
```
(1) `connect` function listens to every change in the `store`.
(2) `mapStateToProps` filters out the changes relevant to the specific component.
(3) `(App)` provide changes to that component (App).
this entire `connect(mapStateToProps)(App)` method returns a new component that's why we `export` it.
The component that will be exported looks like the App component we wrote, but now it also receives the correct data.

### [Redux DevTools](https://github.com/zalmoxisus/redux-devtools-extension)

```js
const store = createStore(
  shoppingListItemReducer,
  window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__()
);
```
The second argument is accessing our browser to find a method called `__REDUX_DEVTOOLS_EXTENSION__`. If that method is there, the method is executed.

