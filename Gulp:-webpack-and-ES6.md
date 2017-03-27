This recipe will guide you through the installation and configuration of [webpack2](https://webpack.js.org/) and [Babel](https://babeljs.io/) (ES6) in the WOK workflow

## Installation and Requirements

Install babel polyfill, core, and webpack and its babel loader

```
npm install babel-core babel-loader  babel-plugin-transform-runtime babel-preset-es2015 webpack json-loader --save-dev
npm install babel-runtime babel-polyfill --save 
```

## webpack / Babel configurations

Create a `webpack.conf.js` file under `build/gulp-config` folder and paste the following code:

```JavaScript
module.exports = (options) => {

    const path = require('path');
    const paths = require('./paths');
    const template = require('lodash/template');
    const webpack = require('webpack');

    const srcPath = paths.toAbsPath('src.assets');
    const destPath = paths.toPath('dist.assets');
    const plugins = [];

    plugins.push(
        new webpack.NoEmitOnErrorsPlugin(),
        new webpack.DefinePlugin({
            __PRODUCTION__: options.production,
            __TARGET__: JSON.stringify(options.target),
            __TARGET_HOST__: JSON.stringify(options.getDeployTarget(options.target) || {}),
            'process.env': {
                'NODE_ENV': JSON.stringify(options.production ? 'production' : 'development') //eslint-disable-line quote-props
            }
        })
    );

    if (options.production) {
        plugins.push(
            new webpack.LoaderOptionsPlugin({
                minimize: true
            }),
            new webpack.optimize.UglifyJsPlugin({
                sourceMap: true,
                compressor: {
                    screw_ie8: true, //eslint-disable-line camelcase
                    warnings: false
                }
            }),
            new webpack.BannerPlugin({
                banner: template(options.banners.application)(options),
                entryOnly: true,
                raw: true
            })
        );
    }

    return {
        context: srcPath,
        entry: {},
        output: {
            path: path.join(process.cwd(), destPath),
            publicPath: destPath.replace(paths.toPath('dist.root'), '').replace(/\\/g, '/') + '/',
            filename: `${paths.get('js')}/[name].js`
        },
        watch: !!options.isWatching,
        devtool: (options.production ? '#source-map' : '#cheap-module-source-map'),
        plugins,
        target: 'web',
        performance: {
            hints: false
        },
        node: {
            fs: 'empty'
        },
        module: {
            rules: [
                { parser: { amd: false } },
                {
                    test: /\.js$/,
                    include: [
                        paths.toAbsPath('src.assets/js')
                    ],
                    loader: 'babel-loader',
                    options: {
                        cacheDirectory: true
                    }
                }, {
                    test: /\.json$/,
                    exclude: /(node_modules|vendors)/,
                    loader: 'json-loader'
                }
            ]
        },
        resolve: {
            modules: ['node_modules', paths.toAbsPath('src.assets/vendors')]
        }
    };
};
```

Next, ensure you have a `.babelrc` file in the project root that looks something like this:

```JSON
{
    "presets": [
        ["es2015", {"loose": true, "modules": false}]
    ],
    "plugins" : [
        ["transform-runtime", {"polyfill": false, "regenerator": false }]
    ]
}
```

**Notes:** 

* the `entry` property will be automatically populated with every top level JavaScript file into the `application/assets/javascripts` folder.

* application source files are loaded by the babel-loader.

## Gulp tasks

Replace existing `build/gulp-tasks/scripts.js` contents with:

```JavaScript
/**
 * JavaScript Related Task
 * ===============================
 */

module.exports = function (gulp, $, options) {

    var path = require('path'),
        _ = require('lodash'),
        webpackConfigDefault = require('../gulp-config/webpack.conf')(options),
        webpack = require('webpack'),
        webpackConfig,
        compiler;

    function getEntryPoints(cwd) {
        var entryObj = {};

        require('glob').sync('./*.js', {
            cwd: cwd
        }).forEach(function (filepath) {
            var entryId = path.basename(filepath, '.js');
            entryObj[entryId] = [filepath];
        });

        return entryObj;
    }


    function compilerCallback(err, stats) {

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
    }

    webpackConfig = _.assign({}, webpackConfigDefault);
    webpackConfig.entry = _.assign({}, webpackConfigDefault.entry, getEntryPoints(webpackConfigDefault.context));


    compiler = webpack(webpackConfig);


    gulp.task('scripts', function (done) {
        compiler.run(function (err, stats) {
            compilerCallback(err, stats);
            if (stats && stats.hasErrors()) {
                done('Error compiling');
            } else {
                done();
            }
        });
    });

    gulp.task('scripts:watch', function (done) {

        var notifier = $.notify({message: 'Scripts Compiled'}),
            bs = require('browser-sync'),
            del = require('del'),
            browserSync = bs.has(options.buildHash) ? bs.get(options.buildHash) : null,
            watcher;


        function createWatcher(webpackCompiler) {
            return webpackCompiler.watch({
                aggregateTimeout: 200,
                poll: false
            }, function (err, stats) {
                compilerCallback(err, stats);
                if (stats && stats.hasErrors()) {
                    notifier.emit('error', new Error('Compilation error!'));
                } else {
                    notifier.write('Scripts Compiled');
                    browserSync && browserSync.reload();
                }
            });
        }


        notifier.on('error', $.notify.onError({
            message: 'Error: <%= error.message %>'
        }));

        //force watching
        if (!options.isWatching) {
            options.isWatching = true;
        }

        watcher = createWatcher(compiler);

        process.on('exit', function () {
            watcher.close(done);
        });


        gulp.watch('*.js', {cwd: webpackConfig.context}, function (event) {
            var filePathFromSrc;

            //also delete removed entry point
            if (event.type === 'deleted') {
                filePathFromSrc = path.relative(options.assetsPath('src.js'), event.path);
                del.sync(path.resolve(options.assetsPath('dist.js'), filePathFromSrc));
                //also external sourcemap
                del.sync(path.resolve(options.assetsPath('dist.js'), filePathFromSrc + '.map'));
            }

            if (event.type === 'added' || event.type === 'deleted') {
                //update entry point list and restart
                watcher.close();
                webpackConfig.entry = _.assign({}, webpackConfigDefault.entry, getEntryPoints(webpackConfig.context));
                compiler = webpack(webpackConfig);
                watcher = createWatcher(compiler);
            }

        });

    });
};
```

This will register two tasks:

* `gulp scripts`: one time script compilation
* `gulp scripts:watch`: launch webpack in watch mode and live-reload browser on change. Will also watch for added / removed entry points

## ES2015 support

To polyfill unsupported ES2015 features you need to include at the top of the first encountered entry point the `babel-polyfill` file.

```js
//line 1 in application.js
import 'babel-polyfill';
``` 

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

You may also want to disable built-in source minification since webpack already does it for you. To do so edit `build/gulp-tasks/views.js` and remove the following lines (around line 88):

```JavaScript
.pipe($.uglify, {preserveComments: 'license'})
.pipe($.header, options.banners.application, {pkg: options.pkg})
```

## Caveats

* Hot reloading and webpack-dev-server are not enabled for simplicity.