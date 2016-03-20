The clientJS file will be the entrypoint for browserify. This means you can still require NPM Plugins, but only access api's that are avalible for the Web, for example you cant use FS.
PadPlus already includes hbsfy and browserifycss, so you can just `require('someCssFile.css')` and `require('someHandlebarsTemplate-hbs')`.
To define global variables, use `global` instead of `window`.

Currently, the official API is the only thing you can use to interact with the client code, but we plan to add more functions and MP as global Variable so you can do something like this:
``````javascript
var originalMethod = MP.foo;
var bar = function(){
    //add your custom code
    originalMethod();//if appropriate, call the original logic
};

MP.foo = bar;//assign your custom method over the original.
```

If you need access to anything specific, feel free to submit an issue or a pr.