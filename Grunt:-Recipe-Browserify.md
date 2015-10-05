This recipe will guide you to setup [**browserify**](http://browserify.org/) in Wok workflow.   
Since browserify generates inline sourcemaps, we'll use [**exorcise**](https://www.npmjs.com/package/exorcist) to move them to external files.

**Note: right now watch mode might not work. See [this issue](https://github.com/jmreidy/grunt-browserify/issues/352) for details**

##Installation and Requirements

Install [grunt-browserify](https://github.com/jmreidy/grunt-browserify) and [grunt-exorcise](https://github.com/mikefrey/grunt-exorcise) plugin:

```bash
npm install grunt-browserify grunt-exorcise --save-dev
```

##Task Configuration

1) Create a `browserify.js` file in `build/grunt-tasks` and paste the following boilerplate code:

```js
module.exports = {
    dev: {
        options: {
            browserifyOptions: {
                //build sourcemaps
                debug: true
            },
            //delegate to watchify
            watch: true
        },
        files: {
            '<%= paths.js %>/application.js': ['<%= paths.assets %>/javascripts/application.js']
        }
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

```
module.exports = {
    dev: {
        options: {},
        files: {
            '<%= paths.js %>/application.js.map': ['<%= paths.js %>/application.js']
        }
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