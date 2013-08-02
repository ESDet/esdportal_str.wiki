School data is available via a read-only API.

The current API base path is /api/1.0/

A development deployment of the API is available at http://v2.dev.portal.excellentschoolsdetroit.org/api/1.0/

The production deployment will live at https://portal.excellentschoolsdetroit.org/api/1.0/ - this will launch sometime around August 5th.

The default output format is XML. Other formats include bencode, json, jsonp, and serialized PHP (php). For example, add ".json/" as a suffix to receive JSON data.

## Resources

Different types of data are available through different resources:

### List all vocabularies

`taxonomy_vocabulary`

### List terms in a vocabulary

`taxonomy_vocabulary/getTree`

POST paramters:
* vid (vocabulary id as found in "list all vocabularies")
* load_entities (bool, whether or not to load additional fields)

Example: get all terms in "schools" vocabulary as JSONP with callback hihihi
```shell
curl -D - --data '{"vid":"4","load_entities":"1"}' --header 'Content-type: application/json' 'http://v2.dev.portal.excellentschoolsdetroit.org/api/1.0/taxonomy_vocabulary/getTree.json/'
```

### Get a term's related content

`taxonomy_term/selectNodes`

POST parameter: tid (term id as found in "List terms in a vocabulary")

Example: get content related to Weston Preparatory Academy as JSON
```shell
curl --data '{"tid":"166"}' --header "Content-type: application/json" -D - 'http://v2.dev.portal.excellentschoolsdetroit.org/api/1.0/taxonomy_term/selectNodes.json'
```

### Retrieve dataset

`views/[view_id]`

[view_id] is one of ESD's [public datasets](Public datasets), for example `meap_2012`

GET parameters:
* filters[bcode]=bcode (optional, return single record)
* limit=n (number of records to return)
* offset=n (offset from start)

Example: get records 11-20 of meap_2012 dataset as serialized PHP
```shell
curl 'http://v2.dev.portal.excellentschoolsdetroit.org/api/1.0/views/meap_2012.php/?limit=10&offset=1'
```

Example: get a single school's data
```shell
curl -g 'http://v2.dev.portal.excellentschoolsdetroit.org/api/1.0/views/meap_2012.json/?filters[bcode]=4066'
```