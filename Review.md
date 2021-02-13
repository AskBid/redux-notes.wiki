- [Not always better to use redux - State vs Store](https://github.com/learn-co-curriculum/react-components-events-actions-and-stores) 
When architecting a user interface, try to use local state and parent props first.
While it is possible to connect any component to our store, one pattern is to only connect **Container components**. Since they are primarily concerned managing state and actions that mutate the state of an app, they tend to be a good place to connect to the store.
**Presentational components** are modular, reusable (and typically small) components that are concerned with "how stuff looks". In this pattern, they are not typically connected to a store. They only receive props and display them.
The benefit of separating presentational components from any Redux specific code is that it makes them highly reusable. They're just React components, after all.

This is only a suggested pattern. Deciding whether or not something should be a container or presentational component is not a definitive decision. Making presentational components stateful by wiring them up to a store is usually quite easy and gets rid of a lot of indirection. For example passing down a lot of different props 5 levels deep is much more error prone than simply connecting the "leaf" component to the store.

It also means we don't need to re-render all the components in between the presentational leaf component that is due to be rendered and the intermediate components that simply pass down the state via props from the container component.