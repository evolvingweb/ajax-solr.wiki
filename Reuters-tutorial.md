## Table of Contents
* __Reuters tutorial__
* [[Step 1: Talk to Solr|Reuters tutorial: step 1]]
* [[Step 2: Add a results widget|Reuters tutorial: step 2]]
* [[Step 3: Add a pager widget|Reuters tutorial: step 3]]
* [[Step 4: Add a tagcloud widget|Reuters tutorial: step 4]]
* [[Step 5: Display the current filters|Reuters tutorial: step 5]]
* [[Step 6: Add a free-text widget|Reuters tutorial: step 6]]
* [[Step 7: Add an autocomplete widget|Reuters tutorial: step 7]]
* [[Step 8: Add a map widget|Reuters tutorial: step 8]]
* [[Step 9: Add a calendar widget|Reuters tutorial: step 9]]
* [[Step 10: Extra credit|Reuters tutorial: wrap-up]]

In this tutorial, we'll go step-by-step through building the <abbr title="asynchronous JavaScript and XML ">AJAX</abbr> Solr [demo site](http://evolvingweb.github.com/ajax-solr/examples/reuters/index.html).

Before we start, we write the HTML to which the JavaScript widgets will attach themselves. In practice, this HTML will often be the non-JavaScript version of your search interface, which you now want to improve with unobtrusive JS. The demo uses [jQuery](http://jquery.com/) and [jQuery UI](http://jqueryui.com/).

[__[What we have so far]__](http://evolvingweb.github.com/ajax-solr/examples/reuters/index.0.html)

[[Now, let's talk to Solr!|Reuters tutorial: step 1]]

### Running the demo locally

If you want to run a local instance of the Solr server used in this demo, [this tarball](https://github.com/downloads/evolvingweb/ajax-solr/reuters_data.tar.gz) contains a Solr index of the [Reuters data](http://kdd.ics.uci.edu/databases/reuters21578/reuters21578.html). **Note: It has not been updated for Solr 4.** Replace the `data` directory of your Solr instance with this tarball's `data` directory. Then, add the following to your `schema.xml` in the `conf` directory of your Solr instance:

    <field name="places" type="string" indexed="true" stored="true" multiValued="true" omitNorms="true" termVectors="true" />
    <field name="countryCodes" type="string" indexed="true" stored="true" multiValued="true" omitNorms="true" termVectors="true" />
    <field name="topics" type="string" indexed="true" stored="true" multiValued="true" omitNorms="true" termVectors="true" />
    <field name="organisations" type="string" indexed="true" stored="true" multiValued="true" omitNorms="true" termVectors="true" />
    <field name="exchanges" type="string" indexed="true" stored="true" multiValued="true" omitNorms="true" termVectors="true" />
    <field name="companies" type="string" indexed="true" stored="true" multiValued="true" omitNorms="true" termVectors="true" />
    <field name="allText" type="text_general" indexed="true" stored="true" multiValued="true" omitNorms="true" termVectors="true" />
    <copyField source="title" dest="allText"/>
    <copyField source="text" dest="allText"/>
    <copyField source="places" dest="allText"/>
    <copyField source="topics" dest="allText"/>
    <copyField source="companies" dest="allText"/>
    <copyField source="exchanges" dest="allText"/>

You may need to replace the `date` field definition with the following (changes `type` to `pdate`):

    <field name="date" type="pdate" indexed="true" stored="true" multiValued="true" omitNorms="true" termVectors="true" />

And this (Solr 3.5.0):

    <field name="dateline" type="string" indexed="true" stored="true" multiValued="true" omitNorms="true" termVectors="true" />

In Solr 4x just add both of them to `schema.xml` and optionally a copyField for dateline:

    <field name="date" type="pdate" indexed="true" stored="true" multiValued="true" omitNorms="true" termVectors="true" />
    <field name="dateline" type="string" indexed="true" stored="true" multiValued="true" omitNorms="true" termVectors="true" />
    <copyField source="exchanges" dest="allText"/>


### Building the Solr index from the Reuters data

These partial instructions are taken from the [SolrJS wiki](http://wiki.apache.org/solr/SolrJS#Creating_the_reuters_example). The commands below will download the data from the [Reuters-21578 Text Categorization Collection](http://kdd.ics.uci.edu/databases/reuters21578/reuters21578.html) and checkout old SolrJS code. The instructions don't yet include adding the Reuters data to the Solr index, because those commands have not been tested. A starting point for that follows the commands below.

```sh
svn checkout --depth empty -r 824380 http://svn.apache.org/repos/asf/lucene/dev/trunk/solr/
svn update -r 824380 --set-depth infinity solr/client/javascript
cd solr/client/javascript/example/reuters/testdata
curl -O http://kdd.ics.uci.edu/databases/reuters21578/reuters21578.tar.gz
tar xf reuters21578.tar.gz
cd ../../..
```

`solr/client/javascript/example/reuters/importer/java/org/apache/solr/solrjs/ReutersService.java` defines an importer, which can be run with `ant reuters-import`. However, the above instructions have not gotten that far, yet.

_(Attribution: The demo site is based on the SolrJS demo site.)_