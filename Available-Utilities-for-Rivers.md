## Twitter Scraper

If your data source is a Twitter account page, there is already a utility to scrape the HTML and return tweet objects.

```javascript
var twitterScraper = require('../lib/twitter-scraper');

module.exports = function(body, options, temporalDataCallback, metaDataCallback) {
    twitterScraper(body, function(err, tweets) {
        
    });
};
```