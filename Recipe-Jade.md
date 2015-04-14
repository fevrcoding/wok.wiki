This recipe will guide you to setup [**jade**](http://jade-lang.com/) as the default template engine in Wok workflow.   

##Installation and Requirements

Install jade via npm:

```
npm install jade --save-dev
```

##Task Configuration

1) Edit `build/grunt-tasks/render.js` and replace its contents with the following boilerplate code:

```js
module.exports = function (grunt) {
    return {
        options: {
            pretty: ' ',
            data: function () {
                var data = {};
                var datapath = grunt.file.expand({
                    filter: function (src) {
                        return grunt.file.isFile(src) && (path.extname(src) === '.json');
                    }
                }, grunt.config.process('<%= paths.fixtures %>/{,*/}*.json'));

                datapath.forEach(function (file) {
                    var filename = path.basename(file, '.json');
                    var keyName = filename.toLowerCase().replace(/[-_\s]+(.)?/g, function (match, c) {
                        return c ? c.toUpperCase() : '';
                    });
                    data[keyName] = grunt.file.readJSON(file);
                });

                data.config = grunt.config();

                return data;
            }
        },
        dev: {
            files: [{
                expand: true,
                cwd: '<%= paths.views %>/',
                src: ['{,*/}*.jade', '!{,*/}_*.*'],
                dest: '<%= paths.html %>',
                ext: '.html'
            }]
        },
        dist: {
            files: [{
                expand: true,
                cwd: '<%= paths.views %>/',
                src: ['{,*/}*.jade', '!{,*/}_*.*'],
                dest: '<%= paths.html %>',
                ext: '.html'
            }]
        }
    };
};
```

3) Enjoy