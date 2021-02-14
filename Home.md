Redux places all of our data in one place -- the state. This state is just a plain JavaScript object. In fact, all the pieces of Redux are plain old JavaScript. It is the pattern, the way the information flows that makes Redux awesome.

To change our application state, we need create an action that holds information for how to update that state. The action, combined with the previous state, produces an updated state.

> Redux encourages storing all of the necessary data in our application in a JavaScript object separate from our components.
> Similar to component state, all our data is held in an object. The difference here is that, since Redux state is separate from the component tree, we can grab any part of this data for any component that needs it, just by connecting the component.

<br>

To **Access** state and make it available for components to connect to, we provide access by wrapping the component tree `<Provider> componenet </Provider>`. This gives us access to Redux functions that allow us to grab state and map it the props being given to a component. Components can then read these props as they were receiving them from a parent component as normal.
In Redux all interactions are structured the same way. Every component we allow can get and update state data regardless of the position of components in a tree. No matter if cousin, sibling or children or ...

<br>

To **Update** data, we must send an action.
```js
// action example
action = {
  type: 'ADD_INTEREST',
  newInterest: {
    name: 'hockey',
    type: 'sport'
  }
}
```
Here, we can imagine that after a user fills out a form and clicks submit, we will create an action that tells Redux how to incorporate the update into the state. Any time we update the state in Redux, we must create an action first. This action is just a plain old JavaScript object.

These actions are also made available to components. Any component we connect will be able to modify the state using an action we've defined.

