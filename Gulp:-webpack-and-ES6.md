This recipe will guide you through the installation and configuration of [webpack](https://webpack.github.io/docs/) and [Babel](https://babeljs.io/) (ES6) in the WOK workflow

## Installation and Requirements

Install babel-core, webpack and webpack babel loader

```
npm install babel-core babel-loader webpack --save-dev
```

## webpack / Babel configurations

Create a `webpack.conf.js` file under `build/gulp-config` folder and paste the following code:

```JavaScript
module.exports = function (options) {

    var path = require('path'),
        _ = require('lodash'),
        webpack = require('webpack');

    var cwd = path.join(process.cwd(), options.assetsPath('src.js')),
        destPath = path.join(options.assetsPath('dist.js'));

    var webpackConfig = {
        context: cwd,
        entry: {
            //prepend polyfill to enable ES6 new features
            application: ['babel-core/polyfill', './application.js']
        },
        output: {
            path: path.join(process.cwd(), destPath),
            publicPath: destPath.replace(options.paths.dist.root, '').replace(/\\/g, '/') + '/',
            filename: '[name].js'
        },
        plugins: [
            new webpack.DefinePlugin({
                'PRODUCTION': options.production
            })
        ],
        module: {
            loaders: [
                {
                    test: /\.js$/,
                    exclude: /(node_modules|assets\/vendors)/,
                    loader: 'babel-loader',
                    query: {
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
                    }
                }
            ]
        }
    };


    if (!options.production) {
        webpackConfig.devtool = '#source-map';
        webpackConfig.debug = true;
    } else {
        webpackConfig.plugins.push(
            new webpack.optimize.DedupePlugin(),
            new webpack.optimize.UglifyJsPlugin({
                sourceMap: false,
                compressor: {
                    screw_ie8: true,
                    warnings: false
                }
            }),
            new webpack.BannerPlugin(
                _.template(options.banners.application)(options),
                {entryOnly: true, raw: true}
            )
        );
    }


    return webpackConfig;
};
```

**Note:** the `entry` property should be populated manually by adding application entry points. 
Always remember to prepend `babel-core/polyfill` file to your bundles in order to enable ES6 feature.

## Gulp tasks

Replace existing `build/gulp-tasks/scripts.js` contents with:

```JavaScript
/**
 * JavaScript Related Task
 * ===============================
 */

module.exports = function (gulp, $, options) {

    var _ = require('lodash'),
        path = require('path'),
        webpack = require('webpack');


    function statsLog(stats) {
        $.util.log((stats || {}).toString({
            colors: $.util.colors.supportsColor,
            hash: false,
            timings: false,
            chunks: false,
            chunkModules: false,
            modules: false,
            children: true,
            version: true,
            cached: false,
            cachedAssets: false,
            reasons: false,
            source: false,
            errorDetails: false
        }));
    }


    gulp.task('scripts', function (done) {

        var webpackConfig = require('../gulp-config/webpack.conf')(options);

        webpack(webpackConfig, function (err, stats) {

            if (err) {
                done(err);
                return err;
            }

            statsLog(stats);
            done();
        });
    });


    gulp.task('scripts:watch', function (done) {
        var webpackConfig = require('../gulp-config/webpack.conf')(options),
            browserSync = require('browser-sync').get(options.buildHash),
            notifier = $.notify({message: 'Scripts Compiled'}),
            callingDone = false;

        webpackConfig.watch = true;

        webpack(webpackConfig, function (err, stats) {
            if (err) {
                done(err);
            }
            if (callingDone) {
                return;
            }
            callingDone = true;
            setTimeout(function () {
                callingDone = false;
            }, 1000);

            statsLog(stats);

            notifier.write('completed');
            browserSync.reload();
        });

        process.on('exit', function () {
            done();
        });

    });
};
```

This will register two tasks:

* `gulp scripts`: one time script compilation
* `gulp scripts:watch`: launch webpack in watch mode and live-reload browser on change

## Workflow integration

Open `build/gulp-tasks/serve.js` and replace these lines:

```JavaScript
gulp.watch([
    assetsPath('src.js') + '/**/*.js',
    '!' + assetsPath('src.js') + '/**/*.{spec,conf}.js'
], ['scripts-watch']);
```

with these line:

```JavaScript
gulp.run('scripts:watch');
```

You may also want to disable built-in source minification since webpack already does it for you. To do so edit `build/gulp-tasks/views.js` and remove the following lines (around line 60):

```JavaScript
.pipe(function () {
    return jsFilter;
})
.pipe($.uglify, {preserveComments: 'license'})
.pipe($.header, options.banners.application, {pkg: options.pkg})
.pipe(function () {
    return jsFilter.restore;
})
```

## Linting

To enable ES6 linting in eslint:

Install `babel-eslint` package

```
npm install babel-eslint --save-dev
```

Edit `.eslintrc` in the project root by adding the following lines:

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



## Caveats

* Hot reloading and webpack-dev-server are not enabled for simplicity.
* This configuration uses external sourcemaps in for development, since that's the most stable and cross browser output for debugging.