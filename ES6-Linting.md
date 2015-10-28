To enable ES6 linting with eslint:

1) Install `eslint`and `babel-eslint` packages globally

```
npm install eslint babel-eslint -g
```

2) Edit `.eslintrc` in the project root by adding the following lines:

```JSON
"parser": "babel-eslint",          // https://github.com/babel/babel-eslint
"ecmaFeatures": {
    "arrowFunctions": true,
    "blockBindings": true,
    "classes": true,
    "defaultParams": true,
    "destructuring": true,
    "forOf": true,
    "generators": false,
    "modules": true,
    "objectLiteralComputedProperties": true,
    "objectLiteralDuplicateProperties": false,
    "objectLiteralShorthandMethods": true,
    "objectLiteralShorthandProperties": true,
    "spread": true,
    "superInFunctions": true,
    "templateStrings": true,
    "jsx": false
},
```

3) Install any [needed extension](http://eslint.org/docs/user-guide/integrations#editors) for your IDE of choice.