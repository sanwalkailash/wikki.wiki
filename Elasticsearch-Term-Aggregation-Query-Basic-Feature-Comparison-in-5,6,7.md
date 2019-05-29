Term Aggregation : A multi-bucket value source based aggregation where buckets are dynamically built - one per unique value.

## Elasticsearch 5.0 Aggregation features.
Query -
`{
    "aggs" : {
        "agg_name" : {
            "terms" : { "field" : "term_name_to_aggregate" },
            "### size" : 100, // set number of hits in response.
            "### order" : { "_count" : "asc" }, // order buckets by doc count
            "### order" : { "_term" : "asc" } // order buckets by term name aphabetically.
            "### min_doc_count": 10 // restrict response with only those hits who have at least satisfying min doc count. 
           "### include" : ".*sport.*" or ["mazda", "honda"], // Filter option to include terms satisfying include condition.
           "### exclude" : "water_.*" or ["mazda", "honda"]// Filter option to leave terms satisfying exclude condition.
        }
    }
}`

Response -
`{
    ...

    "aggregations" : {
        "genres" : {
            "doc_count_error_upper_bound": 0, 
            "sum_other_doc_count": 0, 
            "buckets" : [ 
                {
                    "key" : "jazz",
                    "doc_count" : 10
                },
                {
                    "key" : "rock",
                    "doc_count" : 10
                },
                {
                    "key" : "electronic",
                    "doc_count" : 10
                },
            ]
        }
    }
}`

Query features -
    1. ## limiting records
       * size : We can define number of hits returned on aggregation query.
       * shard_size : When defined, it will determine how many terms the coordinating node will request from each shard.shard_size cannot be smaller than size (as it doesn’t make much sense).
       * min_doc_count : only return terms that match more than a configured number of hits .
    2. ## order : By default, the _buckets_ are ordered by their doc_count descending.
    3. ## Filtering : using the _include_ and _exclude_ parameters which are based on 
          * With partial match : using _strings_ reqular expression.
          * With Exact values : using _arrays_ of exact values.

Response features -
   1. doc_count_error_upper_bound : an upper bound of the error on the document counts for each term.
   2. sum_other_doc_count :  elasticsearch only returns the top terms; this number is the sum of the document counts for all buckets that are not part of the response.
   3. buckets : list of the top buckets.
   4. if we are using multiple shard then document count is approximate because each shard will share its top terms and for one shard term A might be at the top and for another same at the bottom, so in this case we wont get  the doc count from second shard for term A. In short doc count will be <= to actual count in case of multiple sharded index.
  
***

## Elasticsearch 6.0 Aggregation features.
Query -
`GET /_search
{
   "size": 0,
   "aggs": {
      "expired_sessions": {
         "terms": {
            "field": "account_id",
            "### include": { // filter using partitions of response. we can use it for pagination.
               "partition": 0,
               "num_partitions": 20
            },
            "### order": {
               "last_access": "asc"
            }
            "### size" : 1000, // set number of hits in response. 
            "### order" : { "_key" : "asc" } // order buckets by term name alphabetically. Note : Use _key instead of _term in ES-6.
            "### min_doc_count": 10 // restrict response with only those hits who have at least satisfying min doc count. 
         },
         "aggs": {
            "last_access": {
               "max": {
                  "field": "access_date"
               }
            }
         }
      }
   }
}`
Query features -
    1. ## limiting records
       * size : We can define number of buckets returned on aggregation query.
       * shard_size : When defined, it will determine how many terms the coordinating node will request from each shard.shard_size cannot be smaller than size (as it doesn’t make much sense).
       * min_doc_count : only return terms that match more than a configured number of hits .
    2. ## order : By default, the buckets are ordered by their doc_count descending
    3. ## Filtering : using the _include_ and _exclude_ parameters which are based on 
          * ### With partial match : using _strings_ reqular expression.
          * ### With Exact values : using _arrays_ of exact values.
          * ### With partition : Sometimes there are too many unique terms to process in a single request/response pair so it can be useful to break the analysis up into multiple requests. This can be achieved by grouping the field’s values into a number of partitions at query-time and processing only one partition in each request. 
            >  Note : The size setting for the number of results returned needs to be tuned with the num_partitions. For this particular account-expiration example the process for balancing values for size and num_partitions would be as follows:    
                 > Use the cardinality aggregation to estimate the total number of unique account_id values
                 > Pick a value for num_partitions to break the number from 1) up into more manageable chunks
                 > Pick a size value for the number of responses we want from each partition. that is size=ceil(cardinality count/num_partitions)
                 > Run a test request.

Response features -
   1. doc_count_error_upper_bound : an upper bound of the error on the document counts for each term.
   2. sum_other_doc_count :  elasticsearch only returns the top terms; this number is the sum of the document counts for all buckets that are not part of the response.
   3. buckets : list of the top buckets.
   4. if we are using multiple shard then document count is approximate because each shard will share its top terms and for one shard term A might be at the top and for another same at the bottom, so in this case we wont get  the doc count from second shard for term A. In short doc count will be <= to actual count in case of multiple sharded index.
  
***
