[Thunk](https://github.com/learn-co-curriculum/redux-thunk-readme) handles asynchronous calls when working with Redux. 

[exercise](https://github.com/learn-co-students/redux-thunk-lab-online-web-sp-000/tree/master/src)

### Intro
With Thunk, we can incorporate asynchronous code in with our Redux actions. This allows us to continue keeping our components relatively simple and more focused on presentation. In this lesson, we're going to go through what Thunk is and how it is implemented with Redux.
```js
export function fetchAstronauts() {
  const astronauts = fetch('http://api.open-notify.org/astros.json')
                      .then(response => response.json())
  return {
    type: 'ADD_ASTRONAUTS',
    astronauts
  };
}
```
A fetch() request returns something called a Promise. A Promise object is an object that represents some value that will be available later. We can access the data when the promise "resolves" and becomes available by chaining a then() function onto our fetch() call.
Our problem is that `fetchAstronauts()` will still return before the Promise is resolved.

we want to represent the state of the application in between the user asking for data and the application receiving the data. It's almost like each time a user asks for data we want to dispatch two actions to update our state: one to place our state as loading, and another to update the state with the data.

So these are the steps we want to happen when the user wishes to call the API:
1. Invoke `fetchAstronauts()`
1. dispatch an action to indicate that we are loading data.
1. Call the `fetch()` method, which runs, and returns a Promise that we are waiting to resolve.
1. When the Promise resolves, dispatch another action with a payload of the fetched data that gets sent to the reducer.

To achieve this behaviour we need a **middleware** which allow to slightly alter the behaviour of actions and add asynchronous requests.

### Implement
To use **Redux Thunk**:
```js
npm install --save redux-thunk
```
and we implement:
```js
// src/index.js

import React from 'react';
import ReactDOM from 'react-dom';
import { Provider } from 'react-redux';
import { createStore, applyMiddleware } from 'redux';
import thunk from 'redux-thunk';
import rootReducer from './reducers';

const store = createStore(rootReducer, applyMiddleware(thunk));

ReactDOM.render(
  <Provider store={store} >
    <App />
  </Provider>, document.getElementById('container')
)
```
Import in a new function `applyMiddleware()` from `redux`, along with `thunk` from the `redux-thunk` package, and passed in `applyMiddleware(thunk)` as a second argument to `createStore()`.

### How it works
Normally, our action creator returns a plain JavaScript object. Thunk allows us to return a function inside of our action creator.
So we return a function, not an action.
That function will receive the store's `dispatch()` as argument. With that, we can dispatch multiple actions from inside that returned function.

```js
// actions/fetchAstronauts.js
export function fetchAstronauts() {
  return (dispatch) => {
    dispatch({ type: 'START_ADDING_ASTRONAUTS_REQUEST' });
    fetch('http://api.open-notify.org/astros.json')
      .then(response => response.json())
      .then(astronauts => dispatch({ type: 'ADD_ASTRONAUTS', astronauts }));
  };
}
```
Here is the component using Thunk. Note that although we've called a function `fetchAstronauts()`, no actual asynchronous code is in the component.
```js
// ./src/App.js

import React, { Component } from 'react'
import { connect } from 'react-redux'
import { fetchAstronauts } from '../actions/fetchAstronauts'

class App extends Component {

  handleOnClick() {
    this.props.fetchAstronauts()
  }

  render() {
    const astronauts = this.props.astronauts.map(astro => <li key={astro.id}>{astro.name}</li>);

    return(
      <div>
        <button onClick={(event) => this.handleOnClick(event)} />
        {astronauts}
      </div>
    );
  }
};

function mapDispatchToProps(dispatch){
  return { fetchAstronauts: () => dispatch(fetchAstronauts()) }
}

function mapStateToProps(state){
  return {astronauts: state.astronauts}
}

export default connect(mapStateToProps, mapDispatchToProps)(App)
```
```js
// ./src/astronautsReducer.js
function astronautsReducer(state = { astronauts: [], requesting: false }, action) {
  switch (action.type) {

    case 'START_ADDING_ASTRONAUTS_REQUEST':
      return {
        ...state,
        astronauts: [...state.astronauts],
        requesting: true
      }

    case 'ADD_ASTRONAUTS':
      return {
        ...state,
        astronauts: action.astronauts,
        requesting: false
      }

    default:
      return state;
  }
};
```
