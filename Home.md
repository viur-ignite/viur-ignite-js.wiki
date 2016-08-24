**VIUR Ignite JS** is a part of the ViUR Ignite Framework. It's a simple JavaScript library based on jQuery. VIUR Ignite JS elements are appropriate constructed

For a detailed introduction on the ViUR ignite framework and examples have a look at [http://ignite.viur.is](http://ignite.viur.is).


## Install
```
$ npm install viur-ignite-js
```

## Usage
```js
const gulp = require('gulp');
const js = require('viur-ignite-js');

gulp.task('init', function() {
  return js.init();
});

gulp.task('default', function() {
  return js.build();
});
```

Run first the init task with
```
$ gulp init
```
than you can edit the app.js and minfiy the js with
```
$ gulp
```


### Be individual
Call the function with an object of options
```js
gulp.task('default', function() {
  return js.build({
    dest: './output/js'
  });
});
```

The Default options are:
```js
src: './sources/js/app.js',
dest: './appengine/static/js'
```

## Contribution guidelines
* Available for use under the GPL-3.0 license

## Who do I talk to?
* [@phneutral](https://github.com/phneutral)
* [@sveneberth](https://github.com/sveneberth)