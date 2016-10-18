The Jisc Historical Texts platform uses [ElasticSearch software](https://www.elastic.co/products/elasticsearch) to store and index information about series, publications and individual pages that make up the publications on the platform.

The [ElasticSearch API is well documented](https://www.elastic.co/guide/en/elasticsearch/reference/current/index.html)

The ElasticSearch API for the UK Medical Heritage Library on Jisc Historical Texts platform can be accessed at https://ukmhl.historicaltexts.jisc.ac.uk/elasticsearch/ukmhl/

Common search indexes include:

| Index | Definition |
| ------------- | ------------- |
| all | Index of words from across common fields including identifiers, title, author, subject and full text |
| title_all_text | Index of title words |
| author_all_text | Indes of author/editor/contributor names |
| subject_all_text | Index of subject words |
| lifecycle.publication.publisher.name.value_text | Index of publisher names |
| lifecycle.publication.place.name.value_text | Index of publication places | 

You can do a simple search using these indexes using URLs of the form ```https://ukmhl.historicaltexts.jisc.ac.uk/elasticsearch/ukmhl/_search?q=<index>:<search term>```

For example the URL:
https://ukmhl.historicaltexts.jisc.ac.uk/elasticsearch/ukmhl/_search?q=subject_all_text:hygiene

finds all records which have a subject term of 'hygiene' (as allocated by the library which catalogued the item).

The results returned from this type of search will be JSON documents for either [publications](https://github.com/jisc-content/ukmhl-lab-data/wiki/Publication-metadata-JSON), or in some cases [pages](https://github.com/jisc-content/ukmhl-lab-data/wiki/Page-record-JSON)

The ElasticSearch API can be used to do sophisticated querying across the UK Medical Heritage Library texts. Looking at the ElasticSearch queries that are submitted when searching from the Jisc Historical Texts platform web interface (which can be seen in a browser developer console) may provide a [good starting point for writing your own queries](https://github.com/jisc-content/ukmhl-lab-data/wiki/Example-ElasticSearch-query).