# Build a Canvas Data Warehouse on AWS in 30 minutes!
## Introduction
Canvas Data provides a wealth of useful information that can be leveraged in many interesting ways, but there are a few hurdles that can make it hard to even get started:
* The Canvas Data API uses a different authentication mechanism than the one that you're probably already used to using with the Canvas API.
* Data is provided in raw tab-delimited files. To be useful, they typically need to be loaded into some kind of database. 
* For larger tables, data is split across multiple files, each of which must be downloaded and loaded into your database. 
* The size of the data can be unwieldy for use with locally-running tools such as Excel. 
* Maintaining a local database and keeping up with schema changes can be tedious.

This tutorial will show how you can build a data warehouse for your Canvas Data using Amazon Web Services. Besides solving all of the problems above, this cloud-based solution has several advantages compared to maintaining a local database:
* You can easily keep your warehouse up to date by scheduling the synchronization process to run daily.
* You can store arbitrarily large amounts of data very cheaply.
* There are no machines to maintain, operating systems to patch, or software to upgrade.
* You can easily share your Canvas Data Warehouse with colleagues and collaborators. 
## Before we get started
Before you begin this tutorial, you should make sure that you've got an AWS account available, and that you have administrator access. You'll also need an API key and secret for the Canvas Data API. 
## AWS services we'll use
We'll use several different AWS services to build the warehouse:
* S3: we'll store all of the raw data files in an S3 bucket.  Since S3 buckets are unlimited in size and extremely durable, we won't need to worry about running out of space or having a hard drive fail.
* Lambda: we'll use serverless Lambda functions to synchronize files to the S3 bucket.  Since we can launch hundreds or even thousands of Lambda functions in parallel, downloading all of our files is very fast.
* SNS: this service will send us notifications when the synchronization process runs.
* Glue: we'll create a data catalog that describes the contents of our raw files. This creates a "virtual database" of tables and columns. 
* Athena: we'll use this analytics tool along with the Glue data catalog to query the data files directly without having to load them into a database first
* CloudFormation: we'll use AWS' infrastructure automation service to set up all of the pieces above in one easy step!
### Cost
It's important to note that if you follow this tutorial, you'll be creating resources in your AWS account and there is a cost associated with those resources.  However, the costs should be very low. Our own Canvas Data snapshot is currently around 380GB and costs about $8.75/month to store. AWS Lambda includes 400,000 GB-seconds of free usage each month, and running this warehouse should consume less than 50,000 GB-seconds per month. Without the free-tier credits, the Lambda cost would still be less than $1.  Maintaining your Canvas Data Warehouse should cost you less than $10/month. 

Querying your data with Athena may incur additional costs depending on the queries that you run. AWS charges $5 per terabyte scanned for your queries. So -- if we somehow wrote a query that scanned every single record in every single table in our database (all 380GB), it would cost us $1.90.  The actual queries that you run will typically cost pennies.
## Let's build a warehouse!
1. Download the [CloudFormation template](https://raw.githubusercontent.com/Harvard-University-iCommons/canvas-data-aws/master/cloud_formation/canvas_data_aws.yaml).
1. Log into the AWS console and access the CloudFormation service. 
1. Click on the `Create Stack` button
1. On the next screen, leave the `Template is ready` option selected. Below, choose the `Upload a template file` option and click the `Choose file` button.  Upload the CloudFormation template that you downloaded in step 1. Click `Next`.
1.  On the stack details screen, first enter a name for this stack. Something like "canvas-data-warehouse" is fine. Enter your Canvas Data API key and secret in the fields provided. Enter your email address (so that you can receive updates when the synchronization process runs). You can leave the default values for the other parameters. Click `Next`.
1. On the stack options screen, leave all of the default values and click `Next`. 
1. On the review screen, scroll to the bottom and check the box to acknowledge that the template will create IAM resources (roles, in this case). Click the `Create stack` button, and watch as the process begins!

It'll take several minutes for all of the resources defined in the CloudFormation template to be created. You can follow the progress on the Events tab. Once the stack is complete, check your email -- you should have received a message from SNS asking you to confirm your subscription. Click on the link in the email and you'll be all set to receive updates from the data-synchronization process.

Now we're ready to load some data!
## Loading data into the warehouse
Instructure's documentation for the Canvas Data API describes an algorithm for maintaining a snapshot of your current data:

    Make a request to the "sync" API endpoint, and for every file returned:
    - If the filename has been downloaded previously, do not download it
    - If the filename has not yet been downloaded, download it
    After all files have been processed:
    - Delete any local file that isn't in the list of files from the API

The CloudFormation stack that you just created includes an implementation of this algorithm using Lambda functions.  A scheduled job will run the synchronization process every day at 10am UTC, but right now we don't want to wait -- we want to manually kick off the synchronization process and watch the initial set of data get loaded into our warehouse.

To do that, we just need to manually invoke the sync-canvas-data-files function. Back in the AWS console, access the Lambda service.  You'll see the two functions that are used by our warehouse listed -- click on the sync-canvas-data-files function. 

On this screen you can see the details about the Lambda function. We can use the AWS Lambda Console's test feature to invoke the function. Click on the `Configure test events` button, enter a name for your test event (like "manual"), and click `Create`. Now click on the `Test` button, and your Lambda function will be executed.  The console will show an indication that the function is running, and when it's complete you'll see the results.  You'll also receive the results in your email box. 
## Querying your data
When the Lambda function above ran, in addition to downloading all of the raw data files, it created tables in our Glue data catalog. That allows us to open up the Athena console, see the database structure, and run SQL queries. 
<screenshots>
 
