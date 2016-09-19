# Components

## Components for Inplace editing

### Inplace
`<div data-component="Inplace" data-props="{"name":"title"}"></div>`

### asset()
`asset('/css/bootstrap.min.css')`

### data-webdesignio-remove
`<script data-webdesignio-remove="data-webdesignio-remove" src=asset('/client.js')></script>`

### wdio
`<script data-webdesignio-remove="data-webdesignio-remove" src=asset('/client.js')></script>`

### Toolbar
`<div data-webdesignio-remove="data-webdesignio-remove" data-component="Toolbar"></div>`





## Global contents

_package.json_
```
{
  ...,
  "webdesignio": {
    "globals": [
      "logo",
      "header"
    ]
  }
}
```

## Languages

_package.json_
```
{
  ...,
  "webdesignio": {
    "defaultLanguage": "en",
    "languages": [
      "de",
      "en"
    ],
    "noLangFields": [
      "logo"
    ]
  }
}
```


## Register components

_package.json_
```
{
  ...,
  "webdesignio": {
    "components": {
      "Inplace": "@webdesignio/inplace",
      "LoginForm": [
        "./LoginForm.jsx",
        {
          "transform": [
            "react"
          ]
        }
      ],
      "MyComponent": [
        "./MyComponent.jsx",
        {
          "transform": [
            "react"
          ]
        }
      ],
      "Toolbar": [
        "./Toolbar.jsx",
        {
          "transform": [
            "react"
          ]
        }
      ]
    }
  }
}
```

