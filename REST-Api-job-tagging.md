ClusterCockpit uses the [API Platform](https://api-platform.com/) framework for REST APIs.
Relations between entities are represented as dereferenceable IRIs. These are basically the API URL paths.

## Add or remove existing tags for a job

`[PATCH] /api/jobs/{id}`: Alter a job entry. The fields that should be changed are specified as json payload.

Example request body (application/json):
```
{
  "tags": [
    "/api/job_tags/2",
    "/api/job_tags/21"
  ]
}
```
The above example will set the tags with id 2 and 21 to a job. Please note that there will be an error if the tag id does not exist.
Tags are added if not yet set or removed if missing in above request.

Example curl request for setting tags for a specific job. This curl request is generated in the Swagger UI (`<BASEURL>/docs`):
```
curl -X 'PATCH' \
  'http://localhost/api/jobs/1468' \
  -H 'accept: application/ld+json' \
  -H 'X-AUTH-TOKEN: 863ae06090602cbaef2d66b69d706953e50561b6' \
  -H 'Content-Type: application/merge-patch+json' \
  -d '{
  "tags": [
    "/api/job_tags/2",
    "/api/job_tags/21"
  ]
}'
```

## Add a not yet existing tag

To add a new tag use the endpoint `[POST] /api/job_tags`.
Example:
```
curl -X 'POST' \
  'http://localhost/api/job_tags' \
  -H 'accept: application/ld+json' \
  -H 'X-AUTH-TOKEN: 863ae06090602cbaef2d66b69d706953e50561b6' \
  -H 'Content-Type: application/ld+json' \
  -d '{
  "name": "fileio-limited",
  "type": "bottleneck"
}'
```
Tags with identical type and name raise an error.
The API also allows to already specify tagged jobs when creating the tag using the IRI syntax.

To query existing tags use the endpoint `[GET] /api/job_tags`. Paging is disabled for this endpoint. You can filter for exact matches of one or multiple `name` and `type` matches.

Example for getting all tags with type bottleneck:
```
curl -X 'GET' \
  'http://localhost/api/job_tags?type=bottleneck' \
  -H 'accept: application/ld+json' \
  -H 'X-AUTH-TOKEN: 863ae06090602cbaef2d66b69d706953e50561b6'
```

Example for multiple matches for name:
```
curl -X 'GET' \
  'http://localhost/api/job_tags?name[]=throughput-limited&name[]=bandwidth-limited' \
  -H 'accept: application/ld+json' \
  -H 'X-AUTH-TOKEN: 863ae06090602cbaef2d66b69d706953e50561b6'
```

