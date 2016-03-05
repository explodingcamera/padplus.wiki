PadPlus uses [cheerio](https://github.com/cheeriojs/cheerio) to generate html.
Your modifyHtml file needs to export a function that takes two arguments:

``````javascript
module.exports = function ($, config) {
  $('body').append('Its working!');
  $('body').append("PadPlus Version: " + config.version);
  return $;
};
```