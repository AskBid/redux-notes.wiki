- [`createStore()`](https://github.com/AskBid/redux-notes/wiki/createStore()-from-Redux-Lib#createStore)
- [`connect()`](https://github.com/AskBid/redux-notes/wiki/createStore()-from-Redux-Lib#connect)
> - [`mapStateToProps`](https://github.com/AskBid/redux-notes/wiki/createStore()-from-Redux-Lib#mapstatetoprops)
> - [Action Creators](https://github.com/learn-co-curriculum/redux-action-creators)
> - [`mapDispatchToProps`](https://github.com/AskBid/redux-notes/wiki/createStore()-from-Redux-Lib#mapdispatchtoprops)
- [`combineReducers()`]()
- [Redux DevTools](https://github.com/AskBid/redux-notes/wiki/createStore()-from-Redux-Lib#redux-devtools)

### `createStore()`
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

> #### [`mapStateToProps`](https://github.com/AskBid/map-state-to-props-readme-online-web-sp-000)
what `mapStateToProps()` does is clear from its name, it maps the properties of state into props for the component.
```js
const mapStateToProps = (state) => {
  return { items: state.items };
};

export default connect(mapStateToProps)(App);
```
1. `connect` function listens to every change in the `store`.
1. `mapStateToProps` filters out the changes relevant to the specific component.
1. `(App)` provide changes to that component (App).

this entire `connect(mapStateToProps)(App)` method returns a new component that's why we `export` it.
The component that will be exported looks like the App component we wrote, but now it also receives the correct data.

> the `mapStateToProps()` method is executed with each change to the store's state.

> we can call `mapStateToProps()` whatever we want.
> Infact whatever function we pass to the `connect()` will be called each time the state changes, and the first argument to that function will be the state of the store.
> We can even shorten mapStateToProps() down to an anonymous arrow function and pass it directly into connect():
```js
export default connect( state => ({ items: state.items }) )(App);
```

- [Example](https://github.com/AskBid/map-state-to-props-lab-online-web-sp-000/tree/solution/src)

<br>

> #### [`mapDispatchToProps`](https://github.com/AskBid/map-dispatch-to-props-readme-online-web-sp-000)

`mapDispatchToProps()` is used to avoid the component accessing `store` to dispatch action from. 
e.g.:
```js
handleOnClick(){
  this.props.store.dispatch(addItem())
}
```
To keep the component independent from Redux we use `mapDispatchToProps()` together with `connect()`
```js
  handleOnClick = event => {
    this.props.addItem() // Code change: this.props.store.dispatch is no longer being called
  }

...

// Code change: this new function takes in dispatch as an argument
// It then returns an object that contains a function as a value!
// Notice above in handleOnClick() that this function, addItem(),
// is what is called, NOT the addItem action creator itself.
const mapDispatchToProps = dispatch => {
  return {
    addItem: () => {
      dispatch(addItem())
    }
  };
};

export default connect(mapStateToProps, mapDispatchToProps)(App);
```
`connect()` accepts a function for the second argument. This time, again, when `connect()` executes, it calls the second function passed in. However, instead of passing `state` in, it passes in the `dispatch` function.

If we pass in an object instead of `mapDispatchToProps()` `connect()` handles it to the `dispacth()`. The object just needs to contain key/value pairs for each action creator we want to become props.

```js
  handleOnClick = event => {
    this.props.addItem()
  }

...

export default connect(mapStateToProps, { addItem })(App);
```

if there is no `mapStateToProps`
```js
export default connect(null, mapDispatchToProps)(CreateTodo);
```

##### default behaviour
if you don't put a second argument to `connect()`, you still have `this.props.dispatch()` available to us in App. 
If you would rather write `this.props.dispatch({ type: 'INCREASE_COUNT' })` in App, or pass dispatch down to children.


- [Full Example](https://github.com/learn-co-students/map-dispatch-to-props-lab-online-web-sp-000/tree/solution/src)

<br>

### [`combineReducers()`](https://github.com/AskBid/combine-reducers-online-web-sp-000)

The `combineReducers()` function allows us to write two or more separate reducers, then pass each reducer to the `combineReducers()` function to produce a unique reducer to pass to `store`.

```js
import { combineReducers } from "redux";

const rootReducer = combineReducers({
  authors: authorsReducer,
  books: booksReducer
});

export default rootReducer;

function booksReducer(state = [], action) {
  let idx;
  switch (action.type) {
    case "ADD_BOOK":
      return [...state, action.book];

    case "REMOVE_BOOK":
      idx = state.findIndex(book => book.id  === action.id)
      return [...state.slice(0, idx), ...state.slice(idx + 1)];

    default:
      return state;
  }
}

function authorsReducer(state = [], action) {
  let idx;
  switch (action.type) {
    case "ADD_AUTHOR":
      return [...state, action.author];

    case "REMOVE_AUTHOR":
      idx = state.findIndex(author => author.id  === action.id)
      return [...state.slice(0, idx), ...state.slice(idx + 1)];

    default:
      return state;
  }
}
```
We can dispatch actions the same way we always did.

If you want to have more than one reducer respond to the same action, you can.
```js
function booksReducer(state = [], action) {
  let idx;
  switch (action.type) {
    case "ADD_BOOK":
      return [...state, action.book];
...
```
```js
import uuid from "uuid";

function authorsReducer(state = [], action) {
...
    case "ADD_BOOK":
      let existingAuthor = state.filter(
        author => author.authorName === action.book.authorName
      );
      if (existingAuthor.length > 0) {
        return state;
      } else {
        return [...state, { authorName: action.book.authorName, id: uuid() }];
      }
...
```
> **Note:** We're using a useful package, `uuid`, to handle unique ID generation.

is common to separate each reducer into its own file. You could then either import each reducer into a new file, something like `reducers/rootReducer.js`, where `combineReducer` is called. Or you could include `combineReducer` in your `src/index.js` file. For example:

```js
import authorsReducer from './reducers/authorsReducer';
import booksReducer from './reducers/booksReducer';

const rootReducer = combineReducers({
  books: booksReducer,
  authors: authorsReducer
})

const store = createStore(rootReducer, window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__())
...
```

<br>

### [Redux DevTools](https://github.com/zalmoxisus/redux-devtools-extension)

```js
const store = createStore(
  shoppingListItemReducer,
  window.__REDUX_DEVTOOLS_EXTENSION__ && window.__REDUX_DEVTOOLS_EXTENSION__()
);
```
The second argument is accessing our browser to find a method called `__REDUX_DEVTOOLS_EXTENSION__`. If that method is there, the method is executed.

