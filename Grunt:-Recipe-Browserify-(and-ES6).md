This recipe will guide you to setup [**browserify**](http://browserify.org/) in Wok workflow.   
Since browserify generates inline sourcemaps, we'll use [**exorcise**](https://www.npmjs.com/package/exorcist) to move them to external files.

Finally, you may include ES6 support by using **[babel](https://babeljs.io/)** and babelify

**Note: right now watch mode might not work. See [this issue](https://github.com/jmreidy/grunt-browserify/issues/352) for details**

##Installation and Requirements

Install [grunt-browserify](https://github.com/jmreidy/grunt-browserify) and [grunt-exorcise](https://github.com/mikefrey/grunt-exorcise) plugin:

```bash
npm install grunt-browserify grunt-exorcise --save-dev
```

##Task Configuration

1) Create a `browserify.js` file in `build/grunt-tasks` and paste the following boilerplate code:

```js
/*jshint node:true */
module.exports = {
    dev: {
        options: {

            alias: [],

            browserifyOptions: {
                //build sourcemaps
                debug: true
            },
            //delegate to watchify
            watch: true
        },
        files: [
            {
                expand: true,
                cwd: '<%= paths.src.assets %>/',
                src: '<%= paths.js %>/*.js',
                dest: '<%= paths.dist.assets %>'
            }
        ]
    },
    dist: {
        options: {
            browserifyOptions: {
                debug: false
            }
        },
        files: '<%= browserify.dev.files %>'
    }
};
```

2) Create a `exorcise.js` file in `build/grunt-tasks` and paste the following boilerplate code:

```javascript
/*jshint node:true */
module.exports = {
    dev: {
        options: {},
        files: [
            {
                expand: true,
                cwd: '<%= paths.dist.assets %>/',
                src: '<%= paths.js %>/*.js',
                dest: '<%= paths.dist.assets %>',
                ext: '.js.map'
            }
        ]
    }
};
```


3) Comment or delete `js` sub-task in `build/grunt-tasks/copy.js` and build/grunt-tasks/watch.js

4) Edit `build/grunt-tasks/aliases.yml`. Add the development tasks to the **`dev`** list just after the `copy` task

```yml
dev:
  ...
  - browserify:dev
  - exorcise
```

Then add the production sub-task to the **`dist`** list just after the `copy` task

```yml
dist:
  ...
  - browserify:dist
```

5) Enjoy

## Optional: add ES6 Support ([babel](https://babeljs.io/))

1) install babelify

```bash
npm install babelify --save-dev
```

2) add a global task's `options` with the following properties in `build/grunt-tasks/browserify.js`

```javascript
/*jshint node:true */
module.exports = {

    options: {
        require: ['babelify/polyfill'],

        transform: [
            ['babelify', {
                optional: ['strict'],
                loose: [
                    'es6.arrowFunctions',
                    'es6.blockScoping',
                    'es6.classes',
                    'es6.constants',
                    'es6.forOf',
                    'es6.modules',
                    'es6.parameters',
                    'es6.properties.computed',
                    'es6.properties.shorthand',
                    'es6.tailCall',
                    'es6.templateLiterals',
                    'es6.regex.unicode',
                    'es6.regex.sticky'
                ]
            }]
        ],
    },

    dev: {
        //...
    }, 

    dist: {
        //...
    },
};
```
