This recipe will guide you through the installation and configuration of [webpack](https://webpack.github.io/docs/) and [Babel](https://babeljs.io/) (ES6) in the WOK workflow

## Installation and Requirements

Install babel polyfills, core, and webpack and its babel loader

```
npm install babel-polyfill babel-plugin-external-helpers-2  --save
npm install babel-core babel-loader babel-preset-es2015-loose webpack imports-loader  --save-dev
```

## webpack / Babel configurations

Create a `webpack.conf.js` file under `build/gulp-config` folder and paste the following code:

```JavaScript
module.exports = function (options) {

    var path = require('path'),
        _ = require('lodash'),
        webpack = require('webpack');

    var srcPath = path.join(process.cwd(), options.assetsPath('src.js')),
        destPath = path.join(options.assetsPath('dist.js')),
        plugins = [];

    plugins.push(
        new webpack.NoErrorsPlugin(),
        new webpack.DefinePlugin({
            'PRODUCTION': options.production,
            'process.env': {
                'NODE_ENV': JSON.stringify(options.production ? 'production' : 'development')
            }
        })
    );

    if (options.production) {
        plugins.push(
            new webpack.optimize.OccurenceOrderPlugin(),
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

    return {
        context: srcPath,
        entry: {
            application: ['babel-polyfill', './application.js']
        },
        output: {
            path: path.join(process.cwd(), destPath),
            publicPath: destPath.replace(options.paths.dist.root, '').replace(/\\/g, '/') + '/',
            filename: '[name].js'
        },
        watch: !!options.isWatching,
        devtool: (options.production ? null : '#source-map'),
        debug: (options.production === false),
        plugins: plugins,
        module: {
            loaders: [
                {
                    test: /\.js$/,
                    include: /(node_modules|vendors)/,
                    loader: 'imports?define=>false'
                }, {
                    test: /\.js$/,
                    exclude: /(node_modules|vendors)/,
                    loader: 'babel-loader',
                    query: {
                        cacheDirectory: true
                    }
                }
            ]
        }
    };
};
```

Next, create a `.babelrc` file in the project root and paste in these lines:

```JSON
{
    "presets": [
        "es2015-loose",
    ],
    "env": {
        "production": {
            "plugins": ["external-helpers-2"]
        }
    }
}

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


function compilerTask(gulp, $, options) {

    var _ = require('lodash'),
        webpack = require('webpack');

    var webpackConfig = require('../gulp-config/webpack.conf')(options);

    return function _compilerTask(callback, opts) {

        var callingDone = false,
            config = _.defaults(opts || {}, webpackConfig);

        webpack(config, function (err, stats) {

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
                    var assets = stats.toJson().assets.filter(function (asset) {
                        return asset.emitted === true;
                    }).map(function (asset) {
                        return asset.name;
                    });
                    callback(null, assets);
                }
            }
        });
    };
}

module.exports = function (gulp, $, options) {

    gulp.task('scripts', function (done) {
        //lazy init
        var webpackCompiler = compilerTask(gulp, $, options);
        webpackCompiler(done);
    });

    gulp.task('scripts:watch', function (done) {

        var notifier = $.notify({message: 'Scripts Compiled'}),
            webpackCompiler = compilerTask(gulp, $, options),
            browserSync = require('browser-sync').get(options.buildHash);

        notifier.on('error', $.notify.onError({
            message: 'Error: <%= error.message %>'
        }));

        //force watching
        if (!options.isWatching) {
            options.isWatching = true;
        }

        webpackCompiler(function (err/*, assets*/) {
            if (err) {
                notifier.emit('error', new Error('Compilation error!'));
            } else {
                notifier.write('Scripts Compiled');
                browserSync.reload();
            }

        }, {
            watch: true
        });
    });
};


module.exports.compilerTask = compilerTask;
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