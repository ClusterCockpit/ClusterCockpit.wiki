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

