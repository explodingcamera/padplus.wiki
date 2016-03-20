PadPlus uses [cheerio](https://github.com/cheeriojs/cheerio) to generate html.
Your func file needs to export a function that takes two arguments:

``````javascript
module.exports = function (args) {
  var $ = args.$;
  var config = args.config;
  $('body').append('Its working!');
  $('body').append("PadPlus Version: " + config.version);
  return {
    $: $,
    config: config,
  };
};
```

Everything you modify in the config will be written to the padplus.config.js so you can add custom options in there.

If you want to change the musiqpad code, I recommend using regex to just modify the text in the js files. There are also plans to provide hooks for different events.