## About the data & unique IDs

ESD is tracking data about two different, but sometimes related, universes: schools and early childhood centers. Information is culled from many different sources: State of Michigan data exports, scraped data, ESD-collected surveys, and other nonprofits like Great Schools.

The data is keyed with both ESD  identifiers -- we can guarantee these are unique -- as well as with potentially not-so-unique identifiers from other vendors. For example, the State of Michigan identifies schools by an identifier “Building Code” aka BCODE. It isn’t clear how unique this identifier is, so we use our own ID and then look up bcodes based on that to join against state datasets.

A similar problem exists with early childhood centers -- the State identifies them by their License Number, which is an alphanumeric string. It turns out that the alpha part of the string can be removed & it’s still unique as far as we can tell -- we use this to create an “esd_ec_id” early childhood center id… this way we can easily do JOINs against state databases. Just in case the State ends up re-issuing a license number, we still have an internal serial id for early childhood centers.

## An example of how to use the school data API

Say you want to get a list of all the authorizers.

You know that authorizers is one of the portal’s vocabularies, but you need to find its taxonomy ID so you can run related queries.

To list all the vocabularies, GET https://portal.excellentschoolsdetroit.org/api/1.0/taxonomy_vocabulary
In that result, you find that Authorizer is vocabulary id 11.

Now that you have the vid, you can ask the API for all of its terms. You can POST some search parameters like ‘{"vid":"11","load_entities":"1"}’ to https://portal.excellentschoolsdetroit.org/api/1.0/taxonomy_vocabulary/getTree.json -- also provide the formatting you’re using for those parameters as a request header.

Example:
```
curl  --data '{"vid":"11","load_entities":"1"}' --header 'Content-type: application/json' 'https://portal.excellentschoolsdetroit.org/api/1.0/taxonomy_vocabulary/getTree.json/' | python -mjson.tool | less
```

## Base path

The current API base path is https://portal.excellentschoolsdetroit.org/api/1.0/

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

Example: get all terms in "schools" vocabulary as JSON
```shell
curl -D - --data '{"vid":"4","load_entities":"1"}' --header 'Content-type: application/json' 'https://portal.excellentschoolsdetroit.org/api/1.0/taxonomy_vocabulary/getTree.json/'
```

### Get a term's related content

`taxonomy_term/selectNodes`

POST parameter: tid (term id as found in "List terms in a vocabulary")

Example: get content related to Aisha Shule/WEB Dubois Prep. Academy School as JSON
```shell
curl --data '{"tid":"2121"}' --header "Content-type: application/json" -D - 'https://portal.excellentschoolsdetroit.org/api/1.0/taxonomy_term/selectNodes.json'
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
curl 'https://portal.excellentschoolsdetroit.org/api/1.0/views/meap_2012.php/?limit=10&offset=1'
```

Example: get a single school's data
```shell
curl -g 'https://portal.excellentschoolsdetroit.org/api/1.0/views/meap_2012.json/?filters[bcode]=4066'
```

### New special endpoints

#### ec_state_ratings

This endpoint provides the most recent Early Childhood Center state ratings.

#### Get most recent set of ratings for all schools

`ec_state_ratings`

#### Get single school's most recent rating

`ec_state_ratings/:esd_ec_id`