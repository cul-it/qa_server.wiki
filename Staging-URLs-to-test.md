# All URLs should produce results...

| Status | Authority | Subauthority | Service | Action | URL to test | Comment |
| ------ | --------- | ------------ | ------- | ------ | ----------- | ------- |
| X | Agrovoc | | direct | term | http://elr37-dev.library.cornell.edu/qa/show/linked_data/agrovoc_direct/c_9513 | undefined method `each' for nil:NilClass |
| √ | Agrovoc | | direct | search | http://elr37-dev.library.cornell.edu/qa/search/linked_data/agrovoc_direct?q=buttermilk&maxRecords=2 |
| X | dbPedia | | ld4l_cache | term | http://elr37-dev.library.cornell.edu/qa/show/linked_data/dbpedia_ld4l_cache/Barack_Obama | no implicit conversion of nil into String |
| √ | dbPedia | | ld4l_cache | search | http://elr37-dev.library.cornell.edu/qa/search/linked_data/dbpedia_ld4l_cache?q=Barack%20Obama&maxRecords=2 |
| X | geonames | | direct | term | http://elr37-dev.library.cornell.edu/qa/show/linked_data/geonames_direct/6475822 | no implicit conversion of nil into String |
| √ | geonames | | direct | search | http://elr37-dev.library.cornell.edu/qa/search/linked_data/geonames_direct?q=Ithaca&maximumRecords=2 |
| X | geonames | | ld4l_cache | term | http://elr37-dev.library.cornell.edu/qa/show/linked_data/geonames_ld4l_cache/6475822 | no implicit conversion of nil into String ||
| | geonames | | ld4l_cache | search | http://elr37-dev.library.cornell.edu/qa/search/linked_data/geonames_ld4l_cache?q=Ithaca&maxRecords=2 |
| X | LoC genres | | ld4l_cache | term | http://elr37-dev.library.cornell.edu/qa/show/linked_data/locgenres_ld4l_cache/6475822 | no implicit conversion of nil into String |
| | LoC genres | | ld4l_cache | search | http://elr37-dev.library.cornell.edu/qa/search/linked_data/locgenres_ld4l_cache?q=animation&maxRecords=2 |
| | LoC subjects | | ld4l_cache | term | http://elr37-dev.library.cornell.edu/qa/show/linked_data/locsubjects_ld4l_cache/6475822 |
| | LoC subjects | | ld4l_cache | search | http://elr37-dev.library.cornell.edu/qa/search/linked_data/locsubjects_ld4l_cache?q=science&maxRecords=2 |
| | LoC names | | ld4l_cache | term | http://elr37-dev.library.cornell.edu/qa/show/linked_data/locnames_ld4l_cache/6475822 |
| | LoC names | | ld4l_cache | search | http://elr37-dev.library.cornell.edu/qa/search/linked_data/locnames_ld4l_cache?q=mark%20twain&maxRecords=2 |
| | LoC names | personal_name | ld4l_cache | search | http://elr37-dev.library.cornell.edu/qa/search/linked_data/locnames_ld4l_cache/personal_name?q=mark+twain&maxRecords=2 |
| | LoC names | corporate_name | ld4l_cache | search | http://elr37-dev.library.cornell.edu/qa/search/linked_data/locnames_ld4l_cache/corporate_name?q=mark+twain&maxRecords=2 |
| | LoC names | title | ld4l_cache | search | http://elr37-dev.library.cornell.edu/qa/search/linked_data/locnames_ld4l_cache/title?q=mark+twain&maxRecords=2 |
| X | NALT | | direct | term | http://elr37-dev.library.cornell.edu/qa/show/linked_data/nalt_direct/6475822 | no implicit conversion of nil into String |
| X | NALT | | direct | search | http://elr37-dev.library.cornell.edu/qa/search/linked_data/nalt_direct?q=milk&maxRecords=2 | bad argument (expected URI object or URI string) |
| X | NALT | | nalt_cornell | term | http://elr37-dev.library.cornell.edu/qa/show/linked_data/nalt_local/6475822 | no implicit conversion of nil into String |
| X | NALT | | nalt_cornell | search |  http://elr37-dev.library.cornell.edu/qa/search/linked_data/nalt_local?q=milk&maxRecords=2 | Failed to open TCP connection to your.skosmos.server.host:80 (getaddrinfo: Name or service not known) |
| X | OCLCFAST | | direct | term | http://elr37-dev.library.cornell.edu/qa/show/linked_data/oclcfast_direct/1914919 | undefined method `each' for nil:NilClass |
| √ | OCLCFAST | | direct | search | http://elr37-dev.library.cornell.edu/qa/search/linked_data/oclcfast_direct?q=mark%20twain&maximumRecords=2 |
| √ | OCLCFAST | personal_name | direct | search | http://elr37-dev.library.cornell.edu/qa/search/linked_data/oclcfast_direct/personal_name?q=mark%20twain&maximumRecords=2 |
| √ | OCLCFAST | corporate_name | direct | search | http://elr37-dev.library.cornell.edu/qa/search/linked_data/oclcfast_direct/corporate_name?q=mark%20twain&maximumRecords=2 |
| | OCLCFAST | | ld4l_cache | term | http://elr37-dev.library.cornell.edu/qa/show/linked_data/oclcfast_ld4l_cache/1914919 |
| | OCLCFAST | | ld4l_cache | search | http://elr37-dev.library.cornell.edu/qa/search/linked_data/oclcfast_ld4l_cache?q=mark%20twain&maximumRecords=2 |
| | OCLCFAST | personal_name | ld4l_cache | search | http://elr37-dev.library.cornell.edu/qa/search/linked_data/oclcfast_ld4l_cache/personal_name?q=mark%20twain&maximumRecords=2 |
| | OCLCFAST | corporate_name | ld4l_cache | search | http://elr37-dev.library.cornell.edu/qa/search/linked_data/oclcfast_ld4l_cache/corporate_name?q=mark%20twain&maximumRecords=2 |
