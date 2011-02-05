There various words with a particular meaning when used in relation to ElasticSearch, which it can be helpful to be aware of.  The following list contains some of these:

 - Documents.  The items which are stored in ElasticSearch and returned as the result of a search.
 - Field.  Documents in ElasticSearch are stored as a list of fields, each of which has a name and some contents.
 - Term.  A string, attached to a field within a document.  Very roughly, the search engine works by converting the documents into a set of terms, and converting the searches into a set of rules using terms, and checking whether the terms in each document match the rules in the searches.  Often a term will look like a word in a language, or a fragment of a word, but this isn't required.
 - Analyse.  Analysing is a process performed on a piece of text, which converts it from an input format such as a piece of text, into a list of Terms.  This can involve processes such as splitting text according to the whitespace and punctuation, and normalisation processes such as converting the text to lowercase, and performing stemming.
 - Stemming.  A process applied when producing terms, which attempts to ensure that different parts of speech (eg, singular and plural forms of words) produce the same terms.  For example, after stemming, the words "hurry" and "hurries" might both produce the term "hurri". 
 - N-gram.
 - Index.
 - Query.
 - Filter.
 - Search.
 - Parent/Child.
 - Refresh.
 - Optimise.