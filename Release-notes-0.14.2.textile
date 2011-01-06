h1. Release notes: @elasticsearch-0.14.2@

p. Changes made to @HEAD@ since the release of version 0.14.1

[[Back to Release notes index|Release notes]]

h2. New features:
 * Highlighting: Allow to highlight on fields without term ("#585":http://github.com/elasticsearch/elasticsearch/issues/issue/585)

h2. Enhancements:
 * Add @resident@ field cache type ("#602":http://github.com/elasticsearch/elasticsearch/issues/issue/602)
 * Add to node stats the number of times field cache was evicted due to memory constraints ("#603":http://github.com/elasticsearch/elasticsearch/issues/issues/603)

h2. Bug fixes:
 * Non-data master nodes and non-master data nodes fail to store data ("#579":http://github.com/elasticsearch/elasticsearch/issues/issue/579)
 * Highlighting: The result of highlighting for a hit can contain data from another document ("#600":http://github.com/elasticsearch/elasticsearch/issues/issue/600)