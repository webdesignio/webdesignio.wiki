# Components

## Components for Inplace editing

### Inplace
`div(data-component='Inplace' data-props='{"name":"title"}')`

### asset()
`asset('/css/bootstrap.min.css')`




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

