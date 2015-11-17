This recipe will guide you through the installation and configuration of [webpack](https://webpack.github.io/docs/) and [Babel](https://babeljs.io/) (ES6) in the WOK workflow

## Installation and Requirements

Install babel polyfills, core, and webpack and its babel loader

```
npm install babel-polyfill babel-runtime  --save
npm install babel-core babel-loader babel-preset-es2015 babel-plugin-transform-runtime webpack imports-loader  --save-dev
```

## webpack / Babel configurations

Create a `webpack.conf.js` file under `build/gulp-config` folder and paste the following code:

```JavaScript
module.exports = function (options) {

    var path = require('path'),
        webpack = require('webpack');

    var cwd = path.join(process.cwd(), options.assetsPath('src.js')),
        destPath = path.join(options.assetsPath('dist.js'));

    return {
        context: cwd,
        entry: {
            application: ['babel-polyfill', './application.js']
        },
        output: {
            path: path.join(process.cwd(), destPath),
            publicPath: destPath.replace(options.paths.dist.root, '').replace(/\\/g, '/') + '/',
            filename: '[name].js'
        },
        plugins: [
            new webpack.DefinePlugin({
                'PRODUCTION': options.production,
                'process.env': {
                    'NODE_ENV': JSON.stringify(options.production ? 'production' : 'development'),
                }
            })
        ],
        module: {
            loaders: [
                {
                    test: /\.js$/,
                    include: /(node_modules|assets\/vendors)/,
                    loader: 'imports?define=>false'
                }, {
                {
                    test: /\.js$/,
                    exclude: /(node_modules|assets\/vendors)/,
                    loader: 'babel-loader',
                    query: {
                        cacheDirectory: true,
                        presets: [
                            'es2015'
                        ],
                        plugins: [
                            'transform-runtime'
                        ]
                    }
                }
            ]
        }
    };
};
```

**Notes:** 

* the `entry` property should be populated manually by adding application entry points. Always remember to prepend `babel-polyfill` file to your bundles in order to enable ES6 feature.

* application source files are loaded by the babel-loader, while dependencies are loaded by [imports-loader](https://github.com/webpack/imports-loader) with disabled AMD support.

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

    var webpackConfig = require('../gulp-config/webpack.conf')(options);

    function compilerTask(callback) {

        var callingDone = false;

        if (options.isWatching) {
            webpackConfig.watch = true;
        }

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

        webpack(webpackConfig, function (err, stats) {

            if (callingDone) {
                return;
            }
            // Debounce output a little for when in watch mode
            if (options.isWatching) {
                callingDone = true;
                setTimeout(function () {
                    callingDone = false;
                }, 1000);
            }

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

            if (err) {
                throw new $.util.PluginError('webpack', err);
            }

            if (typeof callback === 'function') {
                if (stats && stats.hasErrors()) {
                    callback(true);
                } else {
                    callback();
                }
            }
        });
    }

    gulp.task('scripts', function (done) {
        compilerTask(done);
    });

    gulp.task('scripts:watch', function (done) {

        var notifier = $.notify({message: 'Scripts Compiled'}),
            browserSync = require('browser-sync').get(options.buildHash);

        notifier.on('error', $.notify.onError({
            message: 'Error: <%= error.message %>'
        }));

        //force watching
        if (!options.isWatching) {
            options.isWatching = true;
        }

        compilerTask(function (err) {
            if (err) {
                notifier.emit('error', new Error('Compilation error!'));
            } else {
                notifier.write('Scripts Compiled');
                browserSync.reload();
            }

        });
    });

    return compilerTask;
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

To enable ES6 linting in eslint follow [this recipe](https://github.com/fevrcoding/wok/wiki/ES6-Linting)

## Caveats

* Hot reloading and webpack-dev-server are not enabled for simplicity.
* This configuration uses external sourcemaps in for development, since that's the most stable and cross browser output for debugging.