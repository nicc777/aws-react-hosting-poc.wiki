**_Table of Contents_**

- [Background to the problem](#background-to-the-problem)
- [AWS Infrastructure](#aws-infrastructure)
- [Scenarios Background](#scenarios-background)
- [Scenario 1 Deep Dive](#scenario-1-deep-dive)
- [Scenario 2 Deep Dive](#scenario-2-deep-dive)
- [Scenario 3 Deep Dive](#scenario-3-deep-dive)
- [Other Interesting Discoveries](#other-interesting-discoveries)
  - [CloudFront Cache Policy Challenge](#cloudfront-cache-policy-challenge)
- [References](#references)

# Background to the problem

During experimentation with ReactJS sites on AWS using S3 hosting, I found some challenges when using [react-router](https://reactrouter.com/web/guides/quick-start).

This project demonstrate the issues I ran into as well as the solution I explored to solve my problem.

I do not claim that this is the only or best solution, but it does work for for my particular use case. Others may find it useful too.

If you have alternative suggestions, please open an issue with the link to the relevant implementation examples and I will be happy to add it as a reference on this page.

# AWS Infrastructure

The following diagram shows all the critical elements of this demonstration project:

![AWS Infrastructure](https://github.com/nicc777/aws-react-hosting-poc/raw/main/aws_infrastructue.png)

The Lambda@Edge Lambda Function is only used in 2 of the three scenarios.

# Scenarios Background

TO DO

# Scenario 1 Deep Dive

TO DO

# Scenario 2 Deep Dive

TO DO

# Scenario 3 Deep Dive

TO DO

# Other Interesting Discoveries

## CloudFront Cache Policy Challenge

CloudFront Cache Policies can be configured to forward certain or all or no headers to the origin. In CloudFormation, this behavior is configured by [AWS::CloudFront::CachePolicy ParametersInCacheKeyAndForwardedToOrigin](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/aws-properties-cloudfront-cachepolicy-parametersincachekeyandforwardedtoorigin.html).

In the case of `All` headers being forwarded, this would include the `Host` header. Somewhere in the dark internals of AWS, CLoudFront uses the `Host` header to hold the S3 bucket URL when referring to the origin. This makes sense, as the CloudFront service is basically a proxy. 

The problem is that when you forward all headers, the `Host` header will be replaced with the CloudFront domain, as your web client adds this header when making a request. The error you will see returned to the front emd will include the keyword `NoSuchBucket`. The specific error I saw was:

```xml
<Error>
    <Code>NoSuchBucket</Code>
    <Message>The specified bucket does not exist</Message>
    <BucketName>xxxxxxxxxx.cloudfront.net</BucketName>
    <RequestId>xxxxxxxxxx</RequestId>
    <HostId>r/xxxxxxxxxx/xxxxxxxxxx+xxxxxxxxxx=</HostId>
</Error>
```

The fix is to only allow certain headers to be forwarded.

# References

TO DO
