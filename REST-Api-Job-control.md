ClusterCockpit offers a REST Api to add information on jobs.
In the `develop` branch a API documentation and web-based API test interface is available at http://localhost/api/docs.

## Authentication
The Api is secured using Api keys. The Api key is set in the request header 'X-AUTH-TOKEN'. For correct function of the endpoint the client has to correctly setup the format negotiation in the header of the request. The following header entries must be set (using an example apikey):

* `Accept=application/json`
* `Content-Type=application/json`
* `X-AUTH-TOKEN=3b8b63207da9ec584a3ba15e8a1698e471c1642c`

Api keys can be created in the admin configuration view and are associated with a user. It is recommended to create a dedicated API user that has just the API role.

## REST API for Job meta information

### Start job

`[POST]  /api/jobs/start_job/`: Create a new job entry. All job parameters are specified as  json payload. 

Example request body (application/json):
```
{
  "jobId": 12323134,
  "userId": "user34",
  "clusterId": "titan",
  "numNodes": 2,
  "startTime": 1624624175,
  "nodeList": "e1234|e4356",
  "isRunning": true,
  "jobScript": "optional",
  "projectId": "llg34"
}
```

Schema for Job payload:
```
jobId	  integer  The jobId of this job. REQUIRED
userId 	  string   The userId for this job. REQUIRED
clusterId string   The cluster on which the job was executed. REQUIRED
numNodes  integer  The number of nodes used by the job. REQUIRED
startTime integer  When the job was started. Unix epoch time in seconds. REQUIRED
nodeList  string   The node list of the job. Nodes are separated by | character. REQUIRED
isRunning boolean. Job is currently running. REQUIRED
jobScript string nullable: true The job script of the job. Optional
projectId string   Project Id of Job. Optional
```

Supported responses:
* Code `201`: Job resource created
Response body (application/json):
```
{
  "id": 0,
  "jobId": 12323134,
  "userId": "user34",
  "clusterId": "titan",
  "numNodes": 2,
  "startTime": 1624624175,
  "duration": 0,
  "nodeList": "e1234|e4356",
}
```

* Code `400`: Invalid input
* Code `422`: Unprocessable entity

### Stop job

* `[PATCH]  /api/jobs/stop_job/{JobId}`: Stop a running job. The JobId can be either the batch system `<jobId>`, or `<clusterId>-<jobID>`, or `<clusterId>-<jobId>-<startTime>`, where jobId is the integer id used by your batch system. The stop time of the job is specified as request body in unix epoch time seconds.

Example request body (application/merge-patch+json):
```
{
  "stopTime": 1624624175
}
```

Schema for payload:
```
stopTime integer   When the job stopped in Unix epoch time seconds. Required.
```

Supported responses:
* Code `200`: Job resource updated
Response body (application/json):
```
{
  "jobId": 12323134,
  "stopTime": 1624624175,
  "job": "string"
}
```

* Code `400`: Invalid input
* Code `404`: Resource not found
* Code `422`: Unprocessable entity

## Example requests

### Start job
```
$ curl -X 'POST' \
  'http://monitoring.localhost/api/jobs/start_job/' \
  -H 'accept: application/ld+json' \
  -H 'Content-Type: application/json' \
  -H 'X-AUTH-TOKEN: 9ecb0c2bcc2b174d19c7140e252fd01fa2e20d4a' \
  -d '{
  "jobId": 32423436,
  "userId": "unrz254",
  "clusterId": "emmy",
  "numNodes": 2,
  "startTime": 1619185876 ,
  "nodeList": "e2345|e2324",
  "isRunning": true,
  "jobScript": "string",
  "projectId": "noProject"
}'
```

### Stop job
```
curl -X 'PATCH' \
  'http://monitoring.localhost/api/jobs/stop_job/32423436' \
  -H 'accept: application/json' \
  -H 'Content-Type: application/merge-patch+json' \
  -H 'X-AUTH-TOKEN: 9ecb0c2bcc2b174d19c7140e252fd01fa2e20d4a' \
  -d '{
  "stopTime": 1619189876
}'
```

## Example script

Below is a simple example perl script illustrating how to use the REST Api.

```perl
#!/usr/bin/env perl
use strict;
use warnings;

use REST::Client;
use JSON;
use File::Slurp;

my $HOST = 'http://localhost:8000';
my $APIKEY = '3b8b63207da9ec584a3ba15e8a1698e471c1642c';

sub fetchJob
{
    my $jobID = shift;
    my $jobInfo;
    #Fill the Perl data structure with job infos
    return $jobInfo
}

my $jobID = shift;
my $CMD = shift or die "Usage: $0 [start|stop <jobId>]\n";
my $jobId;

if ( $CMD eq 'stop' ){
    $jobId = shift or die "Usage: $0 stop <jobId>\n";
}

my $client = REST::Client->new();
$client->setHost($HOST);
$client->addHeader('Accept', 'application/json');
$client->addHeader('Content-Type', 'application/json');
$client->addHeader('X-AUTH-TOKEN', $APIKEY);

my $jobInfo = fetchJob($jobID);
my $json = JSON->new->allow_nonref;

if ( $CMD eq 'start' ){
    # Optional: Also add jobScript, adopt this to your environment
    $jobInfo->{'job_script'} = read_file("./$jobID/qsub.sh");
    my $json_content = $json->encode( $jobInfo );
    $client->POST('/api/jobs/start_job/', $json_content);

} elsif ( $CMD eq 'stop' ) {
    $client->PATCH("/api/jobs/stop_job/$jobId", '{"stopTime": }');
} else {
    die "ERROR: Unsupported command!\n";
}

print "Response: ".$client->responseCode ()."\n";
print $client->responseContent();
```