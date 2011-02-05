An analyzer of type `standard` that is built of using [[Standard Tokenizer]], with [[Standard Token Filter]], [[Lower Case Token Filter]], and [[Stop Token Filter]].

The following are settings that can be set for a `standard` analyzer type:

* `stopwords`: A list of stopword to initialize the stop filter with. Defaults to the english stop words.
* `max_token_length`: The maximum token length. If a token is seen that exceeds this length then it is discarded. Defaults to `255`.
