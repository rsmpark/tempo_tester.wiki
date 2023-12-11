### Bad setState 
> _You cannot update a component while rendering a different component_

React will throw a warning when you are trying to set a state while the component is rendering. Either move set the state in useEffect or outside of the component and to its parent.

reference: https://gorannikolovski.com/blog/cannot-update-a-component-while-rendering-a-different-component-react-native

### Context API
> _All consumers of Context are automatically re-rendered_

Ran into issues where updating the state from context will force re-render on any components that's consuming the same context

reference: https://stackoverflow.com/questions/57030018/react-context-with-hooks-prevent-re-render

> _Using context effectively_

Helpful guide to setup Context Provider using custom hooks to expose `useContext`

reference: https://kentcdodds.com/blog/how-to-use-react-context-effectively

> _Context API vs. Redux_

For this project, the added challenge was to decide which state management to apply. Redux seemed overkill and I initially used Context API to manage my state. I've run into difficulties as Context API 

reference: https://github.com/reduxjs/react-redux/blob/v7.1.1/src/components/Provider.js  https://stackoverflow.com/questions/67254562/the-difference-between-context-api-and-redux https://www.scalablepath.com/react/context-api-vs-redux