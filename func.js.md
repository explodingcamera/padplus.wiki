PadPlus uses [cheerio](https://github.com/cheeriojs/cheerio) to generate html.
Your func file needs to export a function that takes two arguments:

``````javascript
const cheerio = require('cheerio');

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

If you're done, you need to export $ so other plugins can modify the html too.
Please don't use this to add `<script>`'s and `<link>`'s, there are clientJS and resources for that.