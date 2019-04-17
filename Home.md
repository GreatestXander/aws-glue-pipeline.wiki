This repo creates a simple job flow that can be used to accept an xml file into an s3 bucket, apply a few transofrmations and send notifications to a concerned e-mail address using the SNS service in AWS. 

The repo includes some basic info including:
policies for the jobs that run in Glue 
policies for the SNS topics 

In the future this should be expanded, in order to cover off a more complex data pipeline, and may include Lambda in order to assist in the transformation, or in the scheduling of the initial Glue job by detecting when a particularly named file has been updated in an S3 bucket.  All of this could also be coordinated using Step Functions. 

 

