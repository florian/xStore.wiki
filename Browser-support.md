lostorage.js works in every browser that supports [web storage](http://caniuse.com/namevalue-storage) 
and [parsing JSON / serializing to JSON](http://caniuse.com/json). That's pretty much every browser you might
want to support except IE6 and 7:

- Internet Explorer 8+
- Mozilla Firefox 3.5+
- Google Chrome 4+
- Safari 4+
- Opera 10.5+

That's a browser share of ~85%. To support IE6/7 I would have to work with IEs proprietary `userData` storage, this would make the library a lot bigger. Since lostorage.js targets web apps, that usually don't have to work on 6 years old browsers, I've decided to keep the library small and not to support IE6/7.

If you need IE6/7 support, you should use an [other](http://microjs.com/#storage) library.