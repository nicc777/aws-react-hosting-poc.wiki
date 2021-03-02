**_Table of Contents_**

- [Introduction](#introduction)
- [Preparations](#preparations)
  - [Step 1 - Cloning this repository](#step-1---cloning-this-repository)
  - [Step 2 - Create AWS S3 Infrastructure](#step-2---create-aws-s3-infrastructure)
    - [Create S3 Artifact Resource](#create-s3-artifact-resource)
    - [Create the Website S3 Bucket](#create-the-website-s3-bucket)
    - [Testing](#testing)
  - [Step 3 - Upload the AWS Lambda Functions to S3](#step-3---upload-the-aws-lambda-functions-to-s3)
- [Preparing for the Scenarios](#preparing-for-the-scenarios)
- [Scenario 1 - Single ReactJS Site hosted in the S3 Bucket Root with no helper Lambda@Edge](#scenario-1---single-reactjs-site-hosted-in-the-s3-bucket-root-with-no-helper-lambdaedge)
  - [Step 1 - Uploading the ReactJS site to S3](#step-1---uploading-the-reactjs-site-to-s3)
  - [Step 2 - Deploying the CloudFront Distribution](#step-2---deploying-the-cloudfront-distribution)
  - [Step 3 - Testing](#step-3---testing)
- [Scenario 2 - Single ReactJS Site hosted in the S3 Bucket in dedicated directory and with Lambda@Edge Helper](#scenario-2---single-reactjs-site-hosted-in-the-s3-bucket-in-dedicated-directory-and-with-lambdaedge-helper)
  - [Step 1 - Uploading the ReactJS site to S3](#step-1---uploading-the-reactjs-site-to-s3-1)
  - [Step 2 - Deploying the Lambda Function](#step-2---deploying-the-lambda-function)
  - [Step 3 - Updating the CloudFront Distribution](#step-3---updating-the-cloudfront-distribution)
  - [Step 4 - Testing](#step-4---testing)
    - [AWS Lambda Function Testing](#aws-lambda-function-testing)
      - [Test 1 - Request to domain (expect redirect)](#test-1---request-to-domain-expect-redirect)
      - [Test 2 - Request to the Redirect URL from test 1 (expect passthrough)](#test-2---request-to-the-redirect-url-from-test-1-expect-passthrough)
    - [CloudFront Testing](#cloudfront-testing)
      - [Test 1 - Request to domain (expect redirect)](#test-1---request-to-domain-expect-redirect-1)
      - [Test 2 - Request to the Redirect URL from test 1 (expect passthrough)](#test-2---request-to-the-redirect-url-from-test-1-expect-passthrough-1)
- [Scenario 3 - 2x Separate ReactJS Sites hosted in the S3 Bucket in dedicated directories and with Lambda@Edge Helper](#scenario-3---2x-separate-reactjs-sites-hosted-in-the-s3-bucket-in-dedicated-directories-and-with-lambdaedge-helper)
  - [Step 1 - Uploading the ReactJS site to S3](#step-1---uploading-the-reactjs-site-to-s3-2)
  - [Step 2 - Deploying the Lambda Function](#step-2---deploying-the-lambda-function-1)
  - [Step 3 - Updating the CloudFront Distribution](#step-3---updating-the-cloudfront-distribution-1)
  - [Step 4 - Testing](#step-4---testing-1)
    - [AWS Lambda Function Testing](#aws-lambda-function-testing-1)
      - [Test 3 - Request to domain and site2 (expect redirect to site 2 home)](#test-3---request-to-domain-and-site2-expect-redirect-to-site-2-home)
      - [Test 4 - Request to the Redirect URL from test 3 (expect passthrough)](#test-4---request-to-the-redirect-url-from-test-3-expect-passthrough)
    - [CloudFront Testing](#cloudfront-testing-1)
      - [Test 3 - Request to domain and site2 (expect redirect to site 2 home)](#test-3---request-to-domain-and-site2-expect-redirect-to-site-2-home-1)
      - [Test 4 - Request to the Redirect URL from test 3 (expect passthrough)](#test-4---request-to-the-redirect-url-from-test-3-expect-passthrough-1)
- [Cleanup Post Testing](#cleanup-post-testing)

# Introduction

It may be a good idea to start with the [discussion around the implementation](Implementation-Discussion) first.

These instructions should be perfect for fairly new or inexperienced users. However, an AWS account and understanding of some basics principles around [AWS CloudFormation](https://docs.aws.amazon.com/cloudformation/index.html) in order to provision the resources in AWS, will be advisable.

More experienced users may use this simply as a reference.

All command line examples shown were tested on a Linux system and assumes some basic command line utilities are available. Windows 10 users should consider [Windows Sub System for Linux, or WSL](https://docs.microsoft.com/en-us/windows/wsl/install-win10) and furthermore consider the Ubuntu distribution when given the option to choose.

You will need to install the AWS Command Line Tools. The instructions for version 2 installation on Linux (used in this guide), [can be found here...](https://docs.aws.amazon.com/cli/latest/userguide/install-cliv2-linux.html)

To test your version run the following command:

```shell
aws --version
```

The expected output should be something like this:

```text
aws-cli/2.1.28 Python/3.8.8 Linux/5.4.0-65-generic exe/x86_64.ubuntu.20 prompt/off
```

# Preparations

## Step 1 - Cloning this repository

Open a terminal and clone this repo. An example is shown below:

```shell
git clone https://github.com/nicc777/aws-react-hosting-poc.git
```

Make sure you are in the project directory:

```shell
cd aws-react-hosting-poc
export PROJECT_DIR=$PWD
```

The environment variable `PROJECT_DIR` will make it easier for the rest of the examples to refer to the project directory.

## Step 2 - Create AWS S3 Infrastructure

### Create S3 Artifact Resource

When provisioning Lambda functions, it's best practice to ZIP up your functions with it's resources (if required), and then upload the ZIP file to an S3 bucket from where you can reference the files in other CloudFormation Templates.

The S3 bucket must have a world-wide unique name in AWS S3. For this purpose we need to set a parameter for the S3 bucket name. The CloudFormation template will create a bucket name in the format `rahms-demo-<<S3_BUCKET_NAME-environment-variable>>-<<bucket-type>>`.

The example below will use your hostname to determine a part of the bucket name, but you can really use any text value for the `S3_BUCKET_NAME` environment variable.

**_Note_**: The second command is a `zsh` command to convert the name to lower case. Refer to [this resource](https://scriptingosx.com/2019/12/upper-or-lower-casing-strings-in-bash-and-zsh/) for more information. We need to do this as S3 bucket names must be all-lowercase.

```shell
export S3_BUCKET_NAME=`hostname`
export S3_BUCKET_NAME=`echo ${S3_BUCKET_NAME:l}`
```

You can do something similar for the project Tag:

```shell
export PROJECT_TAG="https://github.com/nicc777/aws-react-hosting-poc"
```

And finally create the stack:

**_Note_**: The `--profile` parameter refers to an [named profile](https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-profiles.html) you created.

```shell
aws cloudformation create-stack \
--stack-name RahmsDemoS3ArtifactStack \
--template-body file://$PROJECT_DIR/aws_cloudformation/rahms-demo-s3-artifacts.json \
--parameters \
ParameterKey=BucketNameParam,ParameterValue=$S3_BUCKET_NAME \
ParameterKey=ProjectTagParam,ParameterValue=$PROJECT_TAG \
--tags \
Key=Project,Value=$PROJECT_TAG \
--profile personal-cloudformation-admin-user
```

The output from this command should show something like this:

```json
{
    "StackId": "arn:aws:cloudformation:us-east-1:xxxxxxxxxx:stack/RahmsDemoS3ArtifactStack/2f352960-77f8-11eb-a1fc-xxxxxxxxxx"
}
```

Wait about 2 minutes after which you can cjeck the status with the following command:

```shell
aws cloudformation describe-stack-events --stack-name RahmsDemoS3ArtifactStack --profile personal-cloudformation-admin-user
```

The stack would be created succesfully if you see output like this (edit to keep it short):

```json
{
    "StackEvents": [
        {
            "StackId": "arn:aws:cloudformation:us-east-1:xxxxxxxxxx:stack/RahmsDemoS3ArtifactStack/xxxxxxxxxx",
            "EventId": "9d3ea5b0-77fa-11eb-9c8f-xxxxxxxxxx",
            "StackName": "RahmsDemoS3ArtifactStack",
            "LogicalResourceId": "RahmsDemoS3ArtifactStack",
            "PhysicalResourceId": "arn:aws:cloudformation:us-east-1:xxxxxxxxxx:stack/RahmsDemoS3ArtifactStack/8c1bbed0-77fa-11eb-8141-xxxxxxxxxx",
            "ResourceType": "AWS::CloudFormation::Stack",
            "Timestamp": "xxxx-xx-xxTxx:xx:xx.xxxxxx+00:00",
            "ResourceStatus": "CREATE_COMPLETE"
        },
        {
            "StackId": "arn:aws:cloudformation:us-east-1:xxxxxxxxxx:stack/RahmsDemoS3ArtifactStack/8c1bbed0-77fa-11eb-8141-xxxxxxxxxx",
            "EventId": "S3ArtifactBucket-CREATE_COMPLETE-2021-02-26T06:19:40.733Z",
            "StackName": "RahmsDemoS3ArtifactStack",
            "LogicalResourceId": "S3ArtifactBucket",
            "PhysicalResourceId": "rahms-demo-nicc777-g3-3779-artifacts",
            "ResourceType": "AWS::S3::Bucket",
            "Timestamp": "xxxx-xx-xxTxx:xx:xx.xxxxxx+00:00",
            "ResourceStatus": "CREATE_COMPLETE",
            "ResourceProperties": "{\"BucketName\":\"rahms-demo-nicc777-g3-3779-artifacts\",\"Tags\":[{\"Value\":\"https://github.com/nicc777/aws-react-hosting-poc\",\"Key\":\"Project\"}]}"
        },
        ....
    ]
}
```

### Create the Website S3 Bucket

Similar to the above, the following commands will help you create the Website Bucket:

```shell
aws cloudformation create-stack \
--stack-name RahmsDemoS3WebsiteStack \
--template-body file://$PROJECT_DIR/aws_cloudformation/rahms-demo-s3-website.json \
--parameters \
ParameterKey=BucketNameParam,ParameterValue=$S3_BUCKET_NAME \
ParameterKey=ProjectTagParam,ParameterValue=$PROJECT_TAG \
--tags \
Key=Project,Value=$PROJECT_TAG \
--profile personal-cloudformation-admin-user
```
Next, the bucket policy needs to be added, but to do this we first need to update the local policy JSON file with the new bucket name.

To do this, you can run the following commands:

```shell
export WEBSITE_BUCKET_ID=`aws cloudformation describe-stack-resources --stack-name RahmsDemoS3WebsiteStack --profile personal-cloudformation-admin-user | grep PhysicalResourceId | awk -F\" '{print $4}'`
cp -vf $PROJECT_DIR/s3_website_policy.json /tmp/policy.json
sed -i "s/__BUCKET_NAME__/$WEBSITE_BUCKET_ID/g" /tmp/policy.json
```

Next, apply the policy:

```shell
aws s3api put-bucket-policy --bucket $WEBSITE_BUCKET_ID --policy file:///tmp/policy.json --profile personal-cloudformation-admin-user
```

Finally copy some interim HTML files as placeholders for now:

```
aws s3 cp $PROJECT_DIR/other_files/index.html s3://$WEBSITE_BUCKET_ID --profile personal-cloudformation-admin-user 
aws s3 cp $PROJECT_DIR/other_files/error.html s3://$WEBSITE_BUCKET_ID --profile personal-cloudformation-admin-user
```

### Testing

Construct the default URL and retrieve it via `curl`:

```shell
curl -v https://$WEBSITE_BUCKET_ID.s3.amazonaws.com/index.html
```

The output:

```shell
*   Trying xx.xx.xx.xx:443...
* TCP_NODELAY set
* Connected to rahms-demo-xxxxxxxxxx-website.s3.amazonaws.com (xx.xx.xx.xx) port 443 (#0)
  .
  .
  .
*  SSL certificate verify ok.
> GET /index.html HTTP/1.1
> Host: xxxxxxxxxx.s3.amazonaws.com
> User-Agent: curl/7.68.0
> Accept: */*
> 
* Mark bundle as not supporting multiuse
< HTTP/1.1 200 OK
< x-amz-id-2: xxxxxxxxxx
< x-amz-request-id: xxxxxxxxxx
< Date: Sat, 27 Feb 2021 12:46:53 GMT
< Last-Modified: Sat, xx xxx 20xx xx:xx:xx GMT
< ETag: "xxxxxxxxxx"
< Accept-Ranges: bytes
< Content-Type: text/html
< Content-Length: 115
< Server: AmazonS3
< 
<html>
    <head>
        <title>It Works</title>
    </head>
    <body>
        <p>It worked</p>
    </body>
* Connection #0 to host xxxxxxxxxx.s3.amazonaws.com left intact
</html>%                                
```

If you want to see the URL to open in a browser, simply run:

```shell
echo https://$WEBSITE_BUCKET_ID.s3.amazonaws.com/index.html
```

## Step 3 - Upload the AWS Lambda Functions to S3

For the React site to work properly, we need some help from a Lambda function. This is not always required, but it is for this specific implementation.

The functions will be deployed as `Viewer Request` Handlers. You can refer to the AWS CloudFront Developer Guide for more information on [Lambda@Edge](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/lambda-at-the-edge.html) features and options.

To deploy our Lambda functions later in a CloudFormation script, they must exist as ZIP files in the S3 Artifact bucket we created earlier. Therefore, this step simply copies our ZIP files to the Artifacts Bucket.

```shell
export ARTIFACT_BUCKET_ID=`aws cloudformation describe-stack-resources --stack-name RahmsDemoS3ArtifactStack --profile personal-cloudformation-admin-user | grep PhysicalResourceId | awk -F\" '{print $4}'`
aws s3 cp aws_lambda/cloudfront_multisite_react_path_fixer.py.zip s3://$ARTIFACT_BUCKET_ID --profile personal-cloudformation-admin-user 
aws s3 cp aws_lambda/cloudfront_singlesite_react_path_fixer.py.zip s3://$ARTIFACT_BUCKET_ID --profile personal-cloudformation-admin-user 
```

Optional Reading on Lambda Function Deployment: 

* [Deploy Python Lambda functions with .zip file archives](https://docs.aws.amazon.com/lambda/latest/dg/python-package.html)

# Preparing for the Scenarios

The following commands will install the required modules for the test sites and prepare their final builds:

```shell
cd $PROJECT_DIR/single_site ; yarn ; yarn build
cd ../multi_sites/site1 ; yarn ; yarn build
cd ../site2 ; yarn ; yarn build
cd $PROJECT_DIR
```

# Scenario 1 - Single ReactJS Site hosted in the S3 Bucket Root with no helper Lambda@Edge

## Step 1 - Uploading the ReactJS site to S3

Run the following commands to copy the files to S3:

```shell
cd $PROJECT_DIR/single_site/build
aws s3 cp ./ s3://$WEBSITE_BUCKET_ID/ --recursive --include "*" --profile personal-cloudformation-admin-user
```

Check if the files are all there:

```shell
aws s3 ls s3://$WEBSITE_BUCKET_ID/ --recursive --profile personal-cloudformation-admin-user
```

Expected output:

```text
xxxx-xx-xx xx:xx:xx       1031 asset-manifest.json
xxxx-xx-xx xx:xx:xx        128 error.html
xxxx-xx-xx xx:xx:xx       3870 favicon.ico
xxxx-xx-xx xx:xx:xx       3019 index.html
xxxx-xx-xx xx:xx:xx       5347 logo192.png
xxxx-xx-xx xx:xx:xx       9664 logo512.png
xxxx-xx-xx xx:xx:xx        492 manifest.json
xxxx-xx-xx xx:xx:xx         67 robots.txt
xxxx-xx-xx xx:xx:xx        804 static/css/main.2b5e6a6a.chunk.css
xxxx-xx-xx xx:xx:xx       1434 static/css/main.2b5e6a6a.chunk.css.map
xxxx-xx-xx xx:xx:xx     160330 static/js/2.88f303fa.chunk.js
xxxx-xx-xx xx:xx:xx       1290 static/js/2.88f303fa.chunk.js.LICENSE.txt
xxxx-xx-xx xx:xx:xx     458040 static/js/2.88f303fa.chunk.js.map
xxxx-xx-xx xx:xx:xx       4209 static/js/3.bc5cbc33.chunk.js
xxxx-xx-xx xx:xx:xx       9269 static/js/3.bc5cbc33.chunk.js.map
xxxx-xx-xx xx:xx:xx       2366 static/js/main.a2ae1631.chunk.js
xxxx-xx-xx xx:xx:xx       8127 static/js/main.a2ae1631.chunk.js.map
xxxx-xx-xx xx:xx:xx       2353 static/js/runtime-main.fdd78445.js
xxxx-xx-xx xx:xx:xx      12472 static/js/runtime-main.fdd78445.js.map
```

## Step 2 - Deploying the CloudFront Distribution

Run the following command:

```shell
aws cloudformation create-stack \
--stack-name RahmsDemoCloudFrontStack \
--template-body file://$PROJECT_DIR/aws_cloudformation/rahms-demo-single-site-no-lambda.json \
--tags \
Key=Project,Value=$PROJECT_TAG \
--profile personal-cloudformation-admin-user
```

When the template has been applied, get the resource info:

```shell
export CLOUDFRONT_ID=`aws cloudformation describe-stack-resource --stack-name RahmsDemoCloudFrontStack --logical-resource-id RahmsDemoCloudFrontDistribution --profile personal-cloudformation-admin-user | grep PhysicalResourceId | awk -F\" '{print $4 }'`
```


To check if the distribution is ready:

```shell
aws cloudfront get-distribution --id $CLOUDFRONT_ID --profile personal-cloudformation-admin-user | grep Status
```

The distribution is ready when you see `"Status": "Deployed",`.

Finally, get the site URL:

```shell
export SITE_URL=`aws cloudfront get-distribution --id $CLOUDFRONT_ID --profile personal-cloudformation-admin-user | grep DomainName | grep "cloudfront.net" | awk -F\" '{print $4 }'`
```

## Step 3 - Testing

Basic test:

```
curl -v https://$SITE_URL
```

Showing only the relevant lines for a successful deployment:

```shell
01:  *   Trying xx.xx.xx.xx:443...
02:  * TCP_NODELAY set
03:  * Connected to xxxxxxxxxx.cloudfront.net (xx.xx.xx.xx) port 443 (#0)
04:    .
05:    .
06:    .
07:  > GET / HTTP/2
08:  > Host: xxxxxxxxxx.cloudfront.net
09:  > user-agent: curl/7.68.0
10:  > accept: */*
11:  > 
12:  * Connection state changed (MAX_CONCURRENT_STREAMS == 128)!
13:  < HTTP/2 200 
14:  < content-type: text/html
15:  < content-length: 3019
16:     .
17:     .
18:     .
19:  < 
20:  <!doctype html><html lang="en"><head>......</script></body></html>%
```

On line 13, we can see a positive response. The output on line 20 (which has been shortened here), should look exactly like the contents in `$PROJECT_DIR/single_site/build/index.html`.

**_Note_**: Since the output may come back asynchronously, you may see the phrase `* Connection #0 to host xxxxxxxxxx.cloudfront.net left intact` mixed in with the output. This is not strictly part of the HTML - it's just how the shell copes with the output being passed to it.

If you open the URL in a web browser, you should see the web page properly rendered.

# Scenario 2 - Single ReactJS Site hosted in the S3 Bucket in dedicated directory and with Lambda@Edge Helper

## Step 1 - Uploading the ReactJS site to S3

For this scenario, we are going to build on the previous scenario, but it does require a slight change to our S3 site deployment. The following commands will accomplish the change:

```shell
aws s3 rm s3://$WEBSITE_BUCKET_ID --recursive --profile personal-cloudformation-admin-user 
aws s3 cp $PROJECT_DIR/other_files/index.html s3://$WEBSITE_BUCKET_ID --profile personal-cloudformation-admin-user 
aws s3 cp $PROJECT_DIR/other_files/error.html s3://$WEBSITE_BUCKET_ID --profile personal-cloudformation-admin-user
aws s3 cp $PROJECT_DIR/other_files/index.html s3://$WEBSITE_BUCKET_ID/site1/index.html --profile personal-cloudformation-admin-user 
aws s3 cp $PROJECT_DIR/other_files/error.html s3://$WEBSITE_BUCKET_ID/site1/error.html --profile personal-cloudformation-admin-user
aws s3 ls s3://$WEBSITE_BUCKET_ID/ --recursive --profile personal-cloudformation-admin-user
```

The output from the last command should be something like the following:

```shell
xxxx-xx-xx xx:xx:xx        128 error.html
xxxx-xx-xx xx:xx:xx        115 index.html
xxxx-xx-xx xx:xx:xx        128 site1/error.html
xxxx-xx-xx xx:xx:xx        115 site1/index.html
```

And now we re-upload the previous site to the `/site1` sub-directory:

```shell
aws s3 cp $PROJECT_DIR/single_site/build/ s3://$WEBSITE_BUCKET_ID/site1/ --recursive --include "*" --profile personal-cloudformation-admin-user
```

And a quick check should reveal the following (showing commands and output mixed, using `$` as the prompt character):

```shell
$ curl https://$SITE_URL
<html>
    <head>
        <title>It Works</title>
    </head>
    <body>
        <p>It worked</p>
    </body>
</html>%                                                                                                                                                                                                                                                                                                                       
$ curl https://$SITE_URL/site1/
<html>
    <head>
        <title>It Doesn't Work</title>
    </head>
    <body>
        <p>It doesn't work</p>
    </body>
</html>%                                                                                         

$ curl https://$SITE_URL/site1/index.html
<!doctype html><html lang="en">......></html>%
```

## Step 2 - Deploying the Lambda Function

To deploy the Lambda function, run the following command:

```shell
aws cloudformation create-stack \
--stack-name RahmsDemoLambdaStack \
--template-body file://$PROJECT_DIR/aws_cloudformation/rahms-demo-single-site-lambda-function.json \
--parameters \
ParameterKey=SourceBucketNameParam,ParameterValue=$S3_BUCKET_NAME \
ParameterKey=ProjectTagParam,ParameterValue=$PROJECT_TAG \
--tags \
Key=Project,Value=$PROJECT_TAG \
--capabilities CAPABILITY_NAMED_IAM \
--profile personal-cloudformation-admin-user
```

Wait about 2 minutes (5 to be on the safe side), and then list your resources to check if they have all been created:

```shell
aws cloudformation describe-stack-resources --stack-name RahmsDemoLambdaStack --profile personal-cloudformation-admin-user
```

The output will look something like this:

```json
{
    "StackResources": [
        {
            "StackName": "RahmsDemoLambdaStack",
            "StackId": "arn:aws:cloudformation:us-east-1:xxxxxxxxxx:stack/RahmsDemoLambdaStack/5bbab2d0-7a95-11eb-8575-xxxxxxxxxx",
            "LogicalResourceId": "RahmsDemoLambdaFunction",
            "PhysicalResourceId": "RahmsDemoLambdaStack-RahmsDemoLambdaFunction-xxxxxxxxxx",
            "ResourceType": "AWS::Lambda::Function",
            "Timestamp": "xxxx-xx-xxTxx:xx:xx.xxxxxx+00:00",
            "ResourceStatus": "CREATE_COMPLETE",
            "DriftInformation": {
                "StackResourceDriftStatus": "NOT_CHECKED"
            }
        },
        {
            "StackName": "RahmsDemoLambdaStack",
            "StackId": "arn:aws:cloudformation:us-east-1:xxxxxxxxxx:stack/RahmsDemoLambdaStack/5bbab2d0-7a95-11eb-8575-xxxxxxxxxx",
            "LogicalResourceId": "RahmsDemoLambdaFunctionVersion",
            "PhysicalResourceId": "arn:aws:lambda:us-east-1:xxxxxxxxxx:function:RahmsDemoLambdaStack-RahmsDemoLambdaFunction-xxxxxxxxxx:1",
            "ResourceType": "AWS::Lambda::Version",
            "Timestamp": "xxxx-xx-xxTxx:xx:xx.xxxxxx+00:00",
            "ResourceStatus": "CREATE_COMPLETE",
            "DriftInformation": {
                "StackResourceDriftStatus": "NOT_CHECKED"
            }
        },
        {
            "StackName": "RahmsDemoLambdaStack",
            "StackId": "arn:aws:cloudformation:us-east-1:xxxxxxxxxx:stack/RahmsDemoLambdaStack/5bbab2d0-7a95-11eb-8575-xxxxxxxxxx",
            "LogicalResourceId": "RahmsDemoLambdaRole",
            "PhysicalResourceId": "role-lambda-rahms-demo-01",
            "ResourceType": "AWS::IAM::Role",
            "Timestamp": "xxxx-xx-xxTxx:xx:xx.xxxxxx+00:00",
            "ResourceStatus": "CREATE_COMPLETE",
            "DriftInformation": {
                "StackResourceDriftStatus": "NOT_CHECKED"
            }
        }
    ]
}
```

Save the deployed version in an environment variable:

```shell
export LAMBDA_AT_EDGE_ARN=`aws cloudformation describe-stack-resources --stack-name RahmsDemoLambdaStack --profile personal-cloudformation-admin-user | grep 'arn:aws:lambda:' | awk -F\" '{print $4 }'`
```

For testing, we also need the Lambda function name:

```shell
export LAMBDA_FUNCTION_NAME=`aws cloudformation describe-stack-resources --stack-name RahmsDemoLambdaStack --profile personal-cloudformation-admin-user | grep PhysicalResourceId | grep RahmsDemoLambdaStack-RahmsDemoLambdaFunction | grep -v "arn:aws:lambda" | awk -F\" '{print $4 }'`
```

## Step 3 - Updating the CloudFront Distribution

First, we are going to delete our old stack. This may take some time as AWS has to remove all the deployments from all edge regions - and there are a lot.

Run the following command:

```shell
aws cloudformation delete-stack --stack-name RahmsDemoCloudFrontStack --profile personal-cloudformation-admin-user
```

**_Note_**: The delete actions of a CloudFront distribution can typically take anything from 2 to 15 minutes. For this particular stack it should take less than 5 minutes since we don't yet have Lambda@Edge deployed.

And now we can deploy our new stack with the Lambda function:

```shell
aws cloudformation create-stack \
--stack-name RahmsDemoCloudFrontStack \
--template-body file://$PROJECT_DIR/aws_cloudformation/rahms-demo-cloudfront.json \
--tags \
Key=Project,Value=$PROJECT_TAG \
--profile personal-cloudformation-admin-user
```

**_Important_**: You could in practice also created a change-set and just use the new CLoudFormation template. However, I opted to keep things clean. If you prefer working with change-sets, it should be perfectly fine.

In this case, we also need to update some old environment variables:

```shell
export CLOUDFRONT_ID=`aws cloudformation describe-stack-resource --stack-name RahmsDemoCloudFrontStack --logical-resource-id RahmsDemoCloudFrontDistribution --profile personal-cloudformation-admin-user | grep PhysicalResourceId | awk -F\" '{print $4 }'`
export SITE_URL=`aws cloudfront get-distribution --id $CLOUDFRONT_ID --profile personal-cloudformation-admin-user | grep DomainName | grep "cloudfront.net" | awk -F\" '{print $4 }'`
```

## Step 4 - Testing

### AWS Lambda Function Testing

The Lambda function can be independently tested. Because this is a Lambda@Edge deployment deployed for `viewer request` parsing, it will expect the [viewer request data structure](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/lambda-event-structure.html#example-viewer-request) as input.

The response must therefore be in a [viewer response data structure](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/lambda-event-structure.html#lambda-event-structure-response-viewer) format.

#### Test 1 - Request to domain (expect redirect)

Input for this test is in the file `$PROJECT_DIR/other_files/lambda_test_single_site_simple.json`.

Run the test using the following command:

```shell
aws lambda invoke \
--cli-binary-format raw-in-base64-out \
--function-name $LAMBDA_FUNCTION_NAME \
--payload file://$PROJECT_DIR/other_files/lambda_test_single_site_simple.json \
--profile personal-cloudformation-admin-user \
/tmp/response.json
```

The output you expect on the CLI should be:

```json
{
    "StatusCode": 200,
    "ExecutedVersion": "$LATEST"
}
```

The contents of the output file `/tmp/response.json` should be:

```json
{
    "status": "302", 
    "statusDescription": "Found", 
    "headers": {
        "location": [
            {
                "key": "Location", 
                "value": "https://__DIST_ID__.cloudfront.net/site1/index.html?target=/"
            }
        ]
    }
}
```

#### Test 2 - Request to the Redirect URL from test 1 (expect passthrough)

Input for this test is in the file `$PROJECT_DIR/other_files/lambda_test_single_site_site1_home.json`.

Run the test using the following command:

```shell
aws lambda invoke \
--cli-binary-format raw-in-base64-out \
--function-name $LAMBDA_FUNCTION_NAME \
--payload file://$PROJECT_DIR/other_files/lambda_test_single_site_site1_home.json \
--profile personal-cloudformation-admin-user \
/tmp/response.json
```

The output you expect on the CLI should be:

```json
{
    "StatusCode": 200,
    "ExecutedVersion": "$LATEST"
}
```

The contents of the output file `/tmp/response.json` should be:

```json
{
    "clientIp": "xxx.xxx.xxx.xxx", 
    "headers": {
        "host": [
            {
                "key": "Host", 
                "value": "__DIST_ID__.cloudfront.net"
            }
        ], 
        "user-agent": [
            {
                "key": "User-Agent", 
                "value": "curl/7.66.0"
            }
        ], 
        "accept": [
            {
                "key": "accept", 
                "value": "*/*"
            }
        ]
    }, 
    "method": "GET", 
    "querystring": "target=/", 
    "uri": "/site1/index.html"
}
```

### CloudFront Testing

#### Test 1 - Request to domain (expect redirect)

Run the following command:

```shell
curl -v https://$SITE_URL
```

The expected output (trimmed) is below. Look for the redirect:

```shell
*   Trying xxx.xxx.xxx.xxx:443...
   .
   .
   .
> GET / HTTP/2
> Host: xxxxxxxxxx.cloudfront.net
> user-agent: curl/7.68.0
> accept: */*
> 
* Connection state changed (MAX_CONCURRENT_STREAMS == 128)!
< HTTP/2 302 
< content-length: 0
< location: https://xxxxxxxxxx.cloudfront.net/site1/index.html?target=/
   .
   .
   .
* Connection #0 to host d22qumql9loyhe.cloudfront.net left intact
```

Take note of the `location` value for using it in Test 2

#### Test 2 - Request to the Redirect URL from test 1 (expect passthrough)

Run the following command:

```shell
curl -v https://$SITE_URL/site1/index.html?target=/
```

The expected output (trimmed) is below. Look for the redirect:

```shell
*   Trying xxx.xxx.xxx.xxx:443...
   .
   .
   .
> GET /site1/index.html?target=/ HTTP/2
> Host: xxxxxxxxxx.cloudfront.net
> user-agent: curl/7.68.0
> accept: */*
> 
* Connection state changed (MAX_CONCURRENT_STREAMS == 128)!
< HTTP/2 200 
< content-type: text/html
< content-length: 3019
   .
   .
   .
< 
<!doctype html><html lang="en">...></html>
```

# Scenario 3 - 2x Separate ReactJS Sites hosted in the S3 Bucket in dedicated directories and with Lambda@Edge Helper

## Step 1 - Uploading the ReactJS site to S3

As with scenario 2, we reset back to the previous minimal default, but this time preparing also for `site2`:

```shell
aws s3 rm s3://$WEBSITE_BUCKET_ID --recursive --profile personal-cloudformation-admin-user 
aws s3 cp $PROJECT_DIR/other_files/index.html s3://$WEBSITE_BUCKET_ID --profile personal-cloudformation-admin-user 
aws s3 cp $PROJECT_DIR/other_files/error.html s3://$WEBSITE_BUCKET_ID --profile personal-cloudformation-admin-user
aws s3 cp $PROJECT_DIR/other_files/index.html s3://$WEBSITE_BUCKET_ID/site1/index.html --profile personal-cloudformation-admin-user 
aws s3 cp $PROJECT_DIR/other_files/error.html s3://$WEBSITE_BUCKET_ID/site1/error.html --profile personal-cloudformation-admin-user
aws s3 cp $PROJECT_DIR/other_files/index.html s3://$WEBSITE_BUCKET_ID/site2/index.html --profile personal-cloudformation-admin-user 
aws s3 cp $PROJECT_DIR/other_files/error.html s3://$WEBSITE_BUCKET_ID/site2/error.html --profile personal-cloudformation-admin-user
aws s3 ls s3://$WEBSITE_BUCKET_ID/ --recursive --profile personal-cloudformation-admin-user
```

The output from the last command should be something like the following:

```shell
xxxx-xx-xx xx:xx:xx        128 error.html
xxxx-xx-xx xx:xx:xx        115 index.html
xxxx-xx-xx xx:xx:xx        128 site1/error.html
xxxx-xx-xx xx:xx:xx        115 site1/index.html
xxxx-xx-xx xx:xx:xx        128 site2/error.html
xxxx-xx-xx xx:xx:xx        115 site2/index.html
```

This project include a dedicated set of projects for the ReactJS multi-site testing, so they need now to be uploaded to S3:

```shell
aws s3 cp $PROJECT_DIR/multi_sites/site1/build/ s3://$WEBSITE_BUCKET_ID/site1/ --recursive --include "*" --profile personal-cloudformation-admin-user
aws s3 cp $PROJECT_DIR/multi_sites/site2/build/ s3://$WEBSITE_BUCKET_ID/site2/ --recursive --include "*" --profile personal-cloudformation-admin-user
```

## Step 2 - Deploying the Lambda Function

First we need to cleanup our previous experiments, and since there is a dependency between the CloudFront distribution and the Lambda function, we will first delete both stacks:

**_Important_**: According to the [AWS Documentation](https://docs.amazonaws.cn/en_us/AmazonCloudFront/latest/DeveloperGuide/lambda-edge-delete-replicas.html), it can take several hours for the Lambda@Edge functions to be deleted after the CloudFront distribution is deleted. Consider following the instructions in the linked documentation page to manually delete the association first - although it may still take some time for you be able to delete the Lambda Stack (second command below). In my own experience, this takes around 2 hours. Perfect time for a bit of cycling while you wait.

```shell
aws cloudformation delete-stack --stack-name RahmsDemoCloudFrontStack --profile personal-cloudformation-admin-user
aws cloudformation delete-stack --stack-name RahmsDemoLambdaStack --profile personal-cloudformation-admin-user
```

To deploy the Lambda function, run the following command:

```shell
aws cloudformation create-stack \
--stack-name RahmsDemoLambdaStack \
--template-body file://$PROJECT_DIR/aws_cloudformation/rahms-demo-multi-site-lambda-function.json \
--parameters \
ParameterKey=SourceBucketNameParam,ParameterValue=$S3_BUCKET_NAME \
ParameterKey=ProjectTagParam,ParameterValue=$PROJECT_TAG \
--tags \
Key=Project,Value=$PROJECT_TAG \
--capabilities CAPABILITY_NAMED_IAM \
--profile personal-cloudformation-admin-user
```

Wait about 2 minutes (5 to be on the safe side), and then list your resources to check if they have all been created:

```shell
aws cloudformation describe-stack-resources --stack-name RahmsDemoLambdaStack --profile personal-cloudformation-admin-user
```

The output will look something like this:

```json
{
    "StackResources": [
        {
            "StackName": "RahmsDemoLambdaStack",
            "StackId": "arn:aws:cloudformation:us-east-1:xxxxxxxxxx:stack/RahmsDemoLambdaStack/5bbab2d0-7a95-11eb-8575-xxxxxxxxxx",
            "LogicalResourceId": "RahmsDemoLambdaFunction",
            "PhysicalResourceId": "RahmsDemoLambdaStack-RahmsDemoLambdaFunction-xxxxxxxxxx",
            "ResourceType": "AWS::Lambda::Function",
            "Timestamp": "xxxx-xx-xxTxx:xx:xx.xxxxxx+00:00",
            "ResourceStatus": "CREATE_COMPLETE",
            "DriftInformation": {
                "StackResourceDriftStatus": "NOT_CHECKED"
            }
        },
        {
            "StackName": "RahmsDemoLambdaStack",
            "StackId": "arn:aws:cloudformation:us-east-1:xxxxxxxxxx:stack/RahmsDemoLambdaStack/5bbab2d0-7a95-11eb-8575-xxxxxxxxxx",
            "LogicalResourceId": "RahmsDemoLambdaFunctionVersion",
            "PhysicalResourceId": "arn:aws:lambda:us-east-1:xxxxxxxxxx:function:RahmsDemoLambdaStack-RahmsDemoLambdaFunction-xxxxxxxxxx:1",
            "ResourceType": "AWS::Lambda::Version",
            "Timestamp": "xxxx-xx-xxTxx:xx:xx.xxxxxx+00:00",
            "ResourceStatus": "CREATE_COMPLETE",
            "DriftInformation": {
                "StackResourceDriftStatus": "NOT_CHECKED"
            }
        },
        {
            "StackName": "RahmsDemoLambdaStack",
            "StackId": "arn:aws:cloudformation:us-east-1:xxxxxxxxxx:stack/RahmsDemoLambdaStack/5bbab2d0-7a95-11eb-8575-xxxxxxxxxx",
            "LogicalResourceId": "RahmsDemoLambdaRole",
            "PhysicalResourceId": "role-lambda-rahms-demo-01",
            "ResourceType": "AWS::IAM::Role",
            "Timestamp": "xxxx-xx-xxTxx:xx:xx.xxxxxx+00:00",
            "ResourceStatus": "CREATE_COMPLETE",
            "DriftInformation": {
                "StackResourceDriftStatus": "NOT_CHECKED"
            }
        }
    ]
}
```

Update some of our variables:

```shell
export LAMBDA_AT_EDGE_ARN=`aws cloudformation describe-stack-resources --stack-name RahmsDemoLambdaStack --profile personal-cloudformation-admin-user | grep 'arn:aws:lambda:' | awk -F\" '{print $4 }'`

export LAMBDA_FUNCTION_NAME=`aws cloudformation describe-stack-resources --stack-name RahmsDemoLambdaStack --profile personal-cloudformation-admin-user | grep PhysicalResourceId | grep RahmsDemoLambdaStack-RahmsDemoLambdaFunction | grep -v "arn:aws:lambda" | awk -F\" '{print $4 }'`
```

## Step 3 - Updating the CloudFront Distribution

Deploy our new stack with the Lambda function:

```shell
aws cloudformation create-stack \
--stack-name RahmsDemoCloudFrontStack \
--template-body file://$PROJECT_DIR/aws_cloudformation/rahms-demo-cloudfront.json \
--tags \
Key=Project,Value=$PROJECT_TAG \
--profile personal-cloudformation-admin-user
```

**_Important_**: You could in practice also created a change-set and just use the new CLoudFormation template. However, I opted to keep things clean. If you prefer working with change-sets, it should be perfectly fine.

In this case, we also need to update some old environment variables:

```shell
export CLOUDFRONT_ID=`aws cloudformation describe-stack-resource --stack-name RahmsDemoCloudFrontStack --logical-resource-id RahmsDemoCloudFrontDistribution --profile personal-cloudformation-admin-user | grep PhysicalResourceId | awk -F\" '{print $4 }'`
export SITE_URL=`aws cloudfront get-distribution --id $CLOUDFRONT_ID --profile personal-cloudformation-admin-user | grep DomainName | grep "cloudfront.net" | awk -F\" '{print $4 }'`
```

## Step 4 - Testing

### AWS Lambda Function Testing

You can repeat the following two tests from the earlier scenario, which should still work perfectly:

* [Test 1 - Request to domain (expect redirect)](#test-1---request-to-domain-expect-redirect)
* [Test 2 - Request to the Redirect URL from test 1 (expect passthrough)](#test-2---request-to-the-redirect-url-from-test-1-expect-passthrough)

#### Test 3 - Request to domain and site2 (expect redirect to site 2 home)

Input for this test is in the file `$PROJECT_DIR/other_files/lambda_test_multi_site_simple_site2.json`.

Run the test using the following command:

```shell
aws lambda invoke \
--cli-binary-format raw-in-base64-out \
--function-name $LAMBDA_FUNCTION_NAME \
--payload file://$PROJECT_DIR/other_files/lambda_test_multi_site_simple_site2.json \
--profile personal-cloudformation-admin-user \
/tmp/response.json
```

The output you expect on the CLI should be:

```json
{
    "StatusCode": 200,
    "ExecutedVersion": "$LATEST"
}
```

The contents of the output file `/tmp/response.json` should be:

```json
{
    "status": "302", 
    "statusDescription": "Found", 
    "headers": {
        "location": [
            {
                "key": "Location", 
                "value": "https://__DIST_ID__.cloudfront.net/site2/index.html?target=/site2"
            }
        ]
    }
}
```

#### Test 4 - Request to the Redirect URL from test 3 (expect passthrough)

Input for this test is in the file `$PROJECT_DIR/other_files/lambda_test_multi_site_site2_home.json`.

Run the test using the following command:

```shell
aws lambda invoke \
--cli-binary-format raw-in-base64-out \
--function-name $LAMBDA_FUNCTION_NAME \
--payload file://$PROJECT_DIR/other_files/lambda_test_multi_site_site2_home.json \
--profile personal-cloudformation-admin-user \
/tmp/response.json
```

The output you expect on the CLI should be:

```json
{
    "StatusCode": 200,
    "ExecutedVersion": "$LATEST"
}
```

The contents of the output file `/tmp/response.json` should be:

```json
{
    "clientIp": "xxx.xxx.xxx.xxx", 
    "headers": {
        "host": [
            {
                "key": "Host", 
                "value": "__DIST_ID__.cloudfront.net"
            }
        ], 
        "user-agent": [
            {
                "key": "User-Agent", 
                "value": "curl/7.66.0"
            }
        ], 
        "accept": [
            {
                "key": "accept", 
                "value": "*/*"
            }
        ]
    }, 
    "method": "GET", 
    "querystring": "target=/site2", 
    "uri": "/site2/index.html"
}
```

### CloudFront Testing

You can repeat the following two tests from the earlier scenario, which should still work perfectly:

* [Test 1 - Request to domain (expect redirect)](#test-1---request-to-domain-expect-redirect-1)
* [Test 2 - Request to the Redirect URL from test 1 (expect passthrough)](#test-2---request-to-the-redirect-url-from-test-1-expect-passthrough-1)

#### Test 3 - Request to domain and site2 (expect redirect to site 2 home)

Run the following command:

```shell
curl -v https://$SITE_URL/site2
```

The expected output (trimmed) is below. Look for the redirect:

```shell
*   Trying xxx.xxx.xxx.xxx:443...
    .
    .
    .
> GET /site2 HTTP/2
> Host: xxxxxxxxxx.cloudfront.net
> user-agent: curl/7.68.0
> accept: */*
> 
* Connection state changed (MAX_CONCURRENT_STREAMS == 128)!
< HTTP/2 302 
< content-length: 0
< location: https://xxxxxxxxxx.cloudfront.net/site2/index.html?target=/site2
    .
    .
    .
* Connection #0 to host d2v9vqx4c8dc8x.cloudfront.net left intact
```

Take note of the `location` value for using it in Test 2

#### Test 4 - Request to the Redirect URL from test 3 (expect passthrough)

Run the following command:

```shell
curl -v https://$SITE_URL/site2/index.html?target=/site2
```

The expected output (trimmed) is below. Look for the redirect:

```shell
*   Trying xxx.xxx.xxx.xxx:443...
    .
    .
    .
> GET /site2/index.html?target=/site2 HTTP/2
> Host: d2v9vqx4c8dc8x.cloudfront.net
> user-agent: curl/7.68.0
> accept: */*
> 
* Connection state changed (MAX_CONCURRENT_STREAMS == 128)!
< HTTP/2 200 
< content-type: text/html
< content-length: 3019
    .
    .
    .
< 
<!doctype html><html lang="en">....></html>
```

# Cleanup Post Testing

**_Important_**: According to the [AWS Documentation](https://docs.amazonaws.cn/en_us/AmazonCloudFront/latest/DeveloperGuide/lambda-edge-delete-replicas.html), it can take several hours for the Lambda@Edge functions to be deleted after the CloudFront distribution is deleted. Consider following the instructions in the linked documentation page to manually delete the association first - although it may still take some time for you be able to delete the Lambda Stack (second command below).

```shell
aws cloudformation delete-stack --stack-name RahmsDemoCloudFrontStack --profile personal-cloudformation-admin-user
```

Several hours later...

```shell
aws cloudformation delete-stack --stack-name RahmsDemoLambdaStack --profile personal-cloudformation-admin-user
aws cloudformation delete-stack --stack-name RahmsDemoS3WebsiteStack --profile personal-cloudformation-admin-user
aws cloudformation delete-stack --stack-name RahmsDemoS3ArtifactStack --profile personal-cloudformation-admin-user
```

And that's it. All your AWS Resources have been deleted.
