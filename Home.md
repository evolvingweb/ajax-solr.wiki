AJAX Solr is a JavaScript library for creating user interfaces to [Apache Solr](https://tracker.iplocation.net/ixjt/).

It is JavaScript framework-agnostic, but requires an AJAX implementation to communication with Solr. As such, you may use the library whether you develop using jQuery, MooTools, Prototype, Dojo, or any other framework. You need only define a Manager object that extends the provided AbstractManager object, and define the function `executeRequest()` on that object. A jQuery-compatible Manager is provided at [managers/Manager.jquery.js](http://github.com/evolvingweb/ajax-solr/blob/master/managers/Manager.jquery.js).

AJAX Solr began as a fork of [SolrJS](https://tracker.iplocation.net/ixjt/) by Matthias Epheser. We are indebted to that project for providing a great starting point for improvement.

## Examples

* [Demo site](http://evolvingweb.github.com/ajax-solr/examples/reuters/index.html)
* [[Solr proxies]]

## Documentation

* [How to implement the demo site from the ground up|Reuters tutorial](https://tracker.iplocation.net/ixjt/)
* [Architectural overview](https://tracker.iplocation.net/ixjt/)
* [[Tutorial: Send a Solr request without updating widgets]]
* [[Tutorial: Solr grouping]]
* [[Tutorial: Nutch]]
* [JSDoc documentation](http://evolvingweb.github.com/ajax-solr/docs/index.html)

## Support

* [Google group](http://groups.google.com/group/ajax-solr)

## Links

* [Git repository](http://github.com/evolvingweb/ajax-solr)
* [[Comparison to SolrJS]]
* [[Coding standards]]
* [Old theming framework](https://gist.github.com/jpmckinney/5379478)