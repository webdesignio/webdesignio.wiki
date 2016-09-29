# Developing components

Components are tiny (or big) bits of javascript that are mounted onto an element in a website. This document describes the basics of such components and how to develop them. Many components are "universal" which means they have an editing interface which is shown to the logged-in user and an interface that shows the content to a visitor of the hosting website. Components can subscribe to a so-called store to receive updates and consume the website's content. Since a website's content is splitted into "fields", components can often be configured to save their content into user-defined fields. This is considered a best-practice. But it's also possible to build components that don't save content. For example for toggling the website's `isEditable` state. But more on this later.

## Local components vs shared components

There exist two types of components. Shared components that are published on [npm](https://www.npmjs.org) to be used by other people and local components that contain business logic private for your website.

## Quickstart (React and Redux)

webdesignio ships with one so-called *transform* for reactjs. [Here](https://github.com/webdesignio/webdesignio/wiki/Develop-components#using-different-transforms) we describe how to implement components with other technologies. The react-transform uses `ReactDOM.render` to place the component into the DOM and `ReactDOM.renderToStaticMarkup` to render it on the server. The following instructions should be familiar to you if you know react and redux.

If you use our boilerplate created `webdesignio init <website>` (and you should), adding your own local component is easy. Just put it in `src/components/MyComponent.jsx`. And add it to your `package.json` like this:

```json
  ...
  "webdesignio": {
    ...
    "components": {
      ...
      "MyComponent": [
        "./MyComponent.jsx",
        {
          "transform": [
            "react"
          ]
        }
      ]
    }
  }
  ...
```

Don't get confused by the path `./MyComponent.jsx`. It is evaluated relatively to `src/`. And `MyComponent` here is just our sample name, it could be everything. Ok now let's implement our first component.

A component gets a redux store passed as a prop. So you can easily use `react-redux`'s `connect` method to subscribe and consume the page's/object's content. Since this is cumbersome when all you want is implementing a component that edits a single field, we developed the package `@webdesignio/react` which provides tools to ease the development with react and webdesignio. In the following example I'm using the `connectToField` Higher-Order-Component to implement a component that edits the field *title* or the field that the user passes via the `name` prop.

```js
import React from 'react'
import connectToField from '@webdesignio/react/connectToField'

const renderInput = ({ onChange, value }) =>
  <input
    type='text'
    value={value || ''}
    placeholder='Type it'
    onChange={e => onChange(e.target.value)}
  />

const renderB = ({ value }) =>
  <b>{value}</b>

function MyComponent ({ onChange, isEditable, value }) {
  return (
    <div className='my-component'>
      {isEditable
        ? renderInput({ onChange, value })
        : renderB({ value })}
    </div>
  )
}

export default connectToField({ defaultName: 'title' })(MyComponent)
```

The component gets passed three props: `onChange`, `isEditable` and `value`. `onChange` is a function that updates the field that the component is connected to with the value that is passed as argument. This can be any value that is serializable as JSON. `isEditable` is `true` if the user is logged in and the website is editable. And last `value` is the current value of the connected field.

## Using different transforms

*This paragraph is work in progress*

A component can be implemented in a variety of forms. To abstract them, we introduced the term *transform*. A transform is a JavaScript object that implements to methods: `dom` and `string`. Both get the component as parameter and return another function. One thing to mention in this context is that components both get rendered on the server and on the client. The `string` method of the transform is used on the server. It gets passed the props of the component and is expected to return a string to be inserted into the HTML of the rendered page/object. The `dom` method on the other hand is used on the client.