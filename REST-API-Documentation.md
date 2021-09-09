The ClusterCockpit REST API is documented and can be tested with an integrated Swagger UI. This UI is accessible at `<BASEURL?/docs`.
For testing you either have to be logged in as a user that has ROLE_API set or use an existing API Token. In case of using a API token press the Authorize button to provide it to Swagger.

To disable Swagger UI in production you have to remove the following lines:
```
swagger_ui:
    path: /docs
    controller: api_platform.swagger.action.ui
```
at the top of `./config/routes.yaml`.

There are two REST Endpoints that are intended to be used from external:
* `<BASEURL>/api/jobs` - Start, stop and query batch jobs
* `<BASEURL>/api/jobs_tags` - Tag management of batch jobs 

An OpenAPI Schema file is available at `<BASEURL>/api/docs.json`.

You find more details here:
* [Adding jobs](REST-Api-Job-control) 
* [Tag jobs](REST-Api-job-tagging)