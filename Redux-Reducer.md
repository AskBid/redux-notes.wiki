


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

Because it is combining two pieces of information (state and action), reducing this combination into one value, we'll say that it reduces the two into one updated state. For this reason, we call this function a reducer.
```
Action -> Reducer -> Updated State
```
this is the Redux Flow.

Reducer is a [pure function](https://github.com/learn-co-curriculum/redux-flow#reducers-are-pure-functions). If you pay attention we infact return a new object, we don't modify the existing state. Not affecting external elements is a prime characteristic of pure functional fucntion.

### Reducers Examples

```js
export function manageFriends( state={numberOfPresents:0}, action){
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