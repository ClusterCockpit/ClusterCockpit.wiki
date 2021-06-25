ClusterCockpit offers a REST Api to add jobs data. 

## Authentication
The Api is secured using generated Api keys. The api key is set in the request header 'apikey'. For correct function of the endpoint the client has to correctly setup the format negotiation in the header of the request. The following header entries must be set (using an example apikey):

* `Accept=application/json`
* `Content-Type=application/json`
* `apikey=3b8b63207da9ec584a3ba15e8a1698e471c1642c`

Api keys can be created in the configuration panel and are associated with a user. It is recommended to create a dedicated API use that has just the API role.

## REST API for Job meta information

### Start job

`[POST]  /api/jobs/start_job/`: Create a new job entry. All job parameters are specified as  json+ld payload. 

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

* `[PATCH]  /api/jobs/stop_job/{JobId}`: Stop the job. The stop time of the job is specified as request body in unix epoch time.

Example request body (application/merge-patch+json):
```
{
  "stopTime": 1624624175
}
```
Supported responses:
* Code `200`: Job resource updated
Response body (application/json):
```
{
  "jobId": "string",
  "stopTime": 0,
  "job": "string"
}
```

* Code `400`: Invalid input
* Code `404`: Resource not found
* Code `422`: Unprocessable entity

## Example script

Below is a simple example perl script illustrating how to use the REST Api.

```perl
#!/usr/bin/env perl
use v5.10;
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
my $CMD = shift or die "Usage: $0 [start|stop <jobKey>]\n";
my $jobKey;

if ( $CMD eq 'stop' ){
    $jobKey = shift or die "Usage: $0 stop <jobKey>\n";
}

my $client = REST::Client->new();
$client->setHost($HOST);
$client->addHeader('Accept', 'application/json');
$client->addHeader('Content-Type', 'application/json');
$client->addHeader('apikey', $APIKEY);

my $jobInfo = fetchJob($jobID);
my $json = JSON->new->allow_nonref;

if ( $CMD eq 'start' ){
    # Optional: Also add jobScript, adopt this to your environment
    $jobInfo->{'job_script'} = read_file("./$jobID/qsub.sh");
    my $json_content = $json->encode( $jobInfo );
    $client->POST('/api/jobs', $json_content);

} elsif ( $CMD eq 'stop' ) {
    $client->PATCH("/api/jobs/$jobKey?stop_time=$jobInfo->{stop_time}");
} else {
    die "ERROR: Unsupported command!\n";
}

print "Response: ".$client->responseCode ()."\n";
print $client->responseContent();
```