ClusterCockpit offers a REST Api to add jobs and profiling data. 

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
  "jobId": "string",
  "userId": "string",
  "clusterId": "string",
  "numNodes": 0,
  "startTime": 0,
  "duration": 0,
  "nodeList": "string",
  "isRunning": true,
  "jobScript": "string",
  "projectId": "noProject",
  "tags": [
    "string"
  ]
}
```

Supported responses:
* Code `201`: Job resource created
Response body (application/json):
```
{
  "id": 0,
  "jobId": "string",
  "userId": "string",
  "clusterId": "string",
  "numNodes": 0,
  "startTime": 0,
  "duration": 0,
  "nodeList": "string",
  "tags": [
    {
      "name": "string",
      "type": "string"
    }
  ]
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


## JSON format for posting a job

The format for posting a job is illustrated in the following example. The job script entry is optional, all other fields are required and cause a 400 error if missing.

```json
{
   "job_script" : "#!/bin/bash -l\n#\n# allocate 16 nodes (64 CPUs) for 6 hours\n#PBS -l nodes=16:ppn=4,walltime=06:00:00\n#\n# job name \n#PBS -N Sparsejob_33\n#\n# stdout and stderr files\n#PBS -o job33.out -e job33.err\n#\n# first non-empty non-comment line ends PBS options\n\n# jobs always start in $HOME -\n# change to a temporary job directory on $FASTTMP\nmkdir ${FASTTMP}/$PBS_JOBID\ncd ${FASTTMP}/$PBS_JOBID\n# copy input file from location where job was submitted\ncp ${PBS_O_WORKDIR}/inputfile .\n\n# run\nmpirun ${HOME}/bin/a.out -i inputfile -o outputfile\n\n# save output on parallel file system\nmkdir -p ${FASTTMP}/output/$PBS_JOBID\ncp outputfile ${FASTTMP}/output/$PBS_JOBID\ncd \n# get rid of the temporary job dir\nrm -rf ${FASTTMP}/$PBS_JOBID\n",
   "cluster_id" : "emmy",
   "job_id" : "896323.eadm",
   "tags" : [
      "application:Gromacs",
      "project:CH234",
   ],
   "nodes" : [
      "e1102",
      "e1108",
      "e1111",
      "e1114",
      "e1115"
   ],
   "user_id" : "ihhh211",
   "start_time" : "1520974146"
}
```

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