The ClusterCockpit REST API is documented and can be tested with an integrated Swagger UI. This UI is accessible at `<BASEURL?/docs`.
For testing you have either have to be logged in with user that has ROLE_API set or use an existing API Token. In case of using a API token press the Authorize button to provide it to Swagger.

There are two REST Endpoints that are intended to be used from external:
* `<BASEURL>/api/jobs` - Start, stop and query batch jobs
* `<BASEURL>/api/jobs_tags` - Tag management of batch jobs 