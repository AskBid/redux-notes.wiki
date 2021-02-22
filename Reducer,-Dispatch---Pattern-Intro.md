- [Reducers Examples](https://github.com/AskBid/redux-notes/wiki/Reducer,-Dispatch---Pattern-Intro#reducers-examples)
- [Dispatch and Render](https://github.com/AskBid/redux-notes/wiki/Reducer,-Dispatch---Pattern-Intro#dispatch-and-render)
- [Refactored to Commonize for any JavaScript](https://github.com/AskBid/redux-notes/wiki/Reducer,-Dispatch---Pattern-Intro#refactored-to-commonize-for-any-javascript)

### Intro

this is how an action is implemented:
```js
let state = {count: 0}
let action = {type: 'INCREASE_COUNT'}

function changeState(state, action){	  
  switch (action.type) {
    case 'INCREASE_COUNT':
      return {count: state.count + 1}
    case 'DECREASE_COUNT':
      return {count: state.count - 1}
    default:
      return state;
  }
}
```

> Because it is combining two pieces of information (state and action), reducing this combination into one value, we'll say that it reduces the two into one updated state. For this reason, we call this function a reducer.
```
Action -> Reducer -> Updated State
```
this is the Redux Flow.

Reducer is a [pure function](https://github.com/learn-co-curriculum/redux-flow#reducers-are-pure-functions). If you pay attention we infact return a new object, we don't modify the existing state. Not affecting external elements is a prime characteristic of pure functional fucntion.

### Reducers Examples

```js
export function manageFriends(state={friends:[]} , action){
	switch(action.type) {
		case 'ADD_FRIEND':
			return {...state, friends: [...state.friends, action.friend]};
		case 'REMOVE_FRIEND':
			return {friends: [...state.friends.filter(friend => friend.id != action.id)]};
		default:
			return state;
	}
}

export function managePresents(state={numberOfPresents:0}, action){
	switch(action.type) {
		case 'INCREASE':
			return {...state, numberOfPresents: state.numberOfPresents + 1};
		default:
			return state;
	}
}
```

### Dispatch and Render
Currently our reducer functions are not updating the state and not rendering it. For that to happen we can implement code as in the example here. Each time we call `dispatch` we also call `render`, each change of state will render.
```js
let state;

function changeState(state={count: 0}, action){
    switch (action.type) {
      case 'INCREASE_COUNT':
        return {count: state.count + 1}
      default:
        return state;
    }
  }

function render(){
    document.body.textContent = state.count
}

function dispatch(action){
  state = changeState(state, action)
  render()
}

dispatch({ type: '@@INIT' })
// this is jsut to render something when the page just loaded, otherwise would be empty
// @@INIT is just an aribitrary string to trigger `default` in `switch()`
```
Essentially, we take advantage of our state starting off as undefined, and never being undefined again. This means the reducer's default argument can be used to set up the initial state and never be used again.

<br>

### [Refactored to Commonize for any JavaScript](https://github.com/AskBid/redux-create-store-online-web-sp-000)
To avoid `state` to be a global variable and so that every piece of code that would be common to any JavaScript application we can use the following pattern that is wrapped inside of the `createStore` function. Any code that is particular to our application is outside that function.

```js
function createStore(reducer) {
  let state;

  function dispatch(action) {
    state = reducer(state, action);
    render();
  }

  function getState() {
    return state;
  };

  return {
    dispatch,
    getState
  };
};

function reducer(state = { count: 0 }, action) {
  switch (action.type) {
    case 'INCREASE_COUNT':
      return { count: state.count + 1 };

    default:
      return state;
  }
}


function render() {
  let container = document.getElementById('container');
  container.textContent = store.getState().count;
};

let store = createStore(reducer) // createStore takes the reducer as an argument
store.dispatch({ type: '@@INIT' });
let button = document.getElementById('button');

button.addEventListener('click', () => {
  store.dispatch({ type: 'INCREASE_COUNT' });
});
```
What's particular to a specific application?

- How the DOM is updated in our render function
- What events trigger a dispatch method
- How our state should change in response to different actions being dispatched.

These are all implemented outside of our createStore function. 

What is generic to each application following this pattern?

- That a call to dispatch should call a reducer, reassign the state, and render a change.
This is implemented inside the createStore function.

