**_Table of Contents_**

- [Background to the problem](#background-to-the-problem)
- [AWS Infrastructure](#aws-infrastructure)
- [Scenarios Background](#scenarios-background)
- [Scenario 1 Deep Dive](#scenario-1-deep-dive)
  - [Site Routing](#site-routing)
  - [ReactJS and React Router](#reactjs-and-react-router)
  - [The challenge](#the-challenge)
  - [Hacky Solution Available At This Point](#hacky-solution-available-at-this-point)
- [Scenario 2 Deep Dive](#scenario-2-deep-dive)
- [Scenario 3 Deep Dive](#scenario-3-deep-dive)
- [Other Interesting Discoveries](#other-interesting-discoveries)
  - [CloudFront Cache Policy Challenge](#cloudfront-cache-policy-challenge)
  - [React Bundle Size Challenges and Code Splitting](#react-bundle-size-challenges-and-code-splitting)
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

There are three scenarios I use to explore the problem and possible solutions. These are:

| Scenario | Description                                                                                                                  |
|:--------:|------------------------------------------------------------------------------------------------------------------------------|
| 1        | Basic hosting example to demonstrate the challenge                                                                           |
| 2        | Simple solution to work around the challenge, using a Lambda@Edge helper function with some logic in the ReactJS app as well |
| 3        | A more complex scenario where we have 2 ReactJS sites hosted in the same S3 bucket, each in a different directory            |

Please refer to the [instructions](Instructions) page for guidance as to how to implement the changes required to reproduce these scenarios in your own environment.

# Scenario 1 Deep Dive

You will see from the source code of the [ReactJS Project](https://github.com/nicc777/aws-react-hosting-poc/tree/main/single_site/src) that this is a very simple 2 page site. The `Home` page has a link to a another page (called `Page 1`). 

The routing is configured in the `index.js` file.

The front-page itself is in `App.js` and the other page in `site1page1.js`

When you open the site in your browser, as hosted in AWS CloudFront, you should see something like this:

![home page](https://github.com/nicc777/aws-react-hosting-poc/raw/main/scenario_1_01.png)

You will notice that in the URL bar, the URL changed and the path is now `/site1/home`.

How did that happen?

## Site Routing

Referring to the `index.js` site, let's walk through the routing.

The `base` variable declared on line 17 is used in the routing configuration again on line 84. This is the first portion of the URL you see in the Browser. The actual home page and other page is defined in lines 21 to 30 and the routing is implemented in lines 86 to 92.

**_Important_**: Line 94 should be ignored for now - this is the "magic" part we will explore later...

Therefore, when your browser make the request to the home page, the `index.html` file in the S3 bucket will render.

In this file, the actual "compiled" JavaScript will load - your ReactJS Site. In this code, the home page is defined in `App.js` and will render - but - the JavaScript will update the URL **without** doing a HTTP Redirect.

A full example of what happens on the network in included as a HAR file (read more about HAR files [here](https://en.wikipedia.org/wiki/HAR_(file_format))).

Similarly, if you click on the link to view the other page, the URL will be updated to `/site1/page1`, but without a HTTP redirect. The result is the other page being displayed:

![Page 1](https://github.com/nicc777/aws-react-hosting-poc/raw/main/scenario_1_02.png)

## ReactJS and React Router

How I understand this to work is that your "pages" are nothing more than just components and by default all the JavaScript (your whole ReactJS project) loads when the `index.html` page is rendered and the associated JavaScript resources are loaded. 

Therefore, everything (all the components) are already available to the browser. No other requests have to be made.

The "routing" you observe is therefore not real routing to resources on the origin, but mainly in your browser (in memory).

**_Note_**: Also refer to [React Bundle Size Challenges and Code Splitting](#react-bundle-size-challenges-and-code-splitting) later in this document...

## The challenge

Follow these steps for this experiment:

1. Click on the page 1 link.
2. Copy the URL in the URL bar
3. Open another browser window or tab
4. Paste the URL and press enter

You should now see the our standard error page rendering:

![Error Screen](https://github.com/nicc777/aws-react-hosting-poc/raw/main/scenario_1_03.png)

Why did this happen?

This time the browser made an HTTP request to the `/site1/page1` resource and CloudFront forwarded this request to S3, which in turn tried to load the physical object `/site1/page1`. Since this object does not exist on S3, the error configuration kicks in and the `error.html` page is rendered instead.

You can therefore also not bookmark this page, as you will be greeted by the same error in the future when you try to visit this page directly again.

## Hacky Solution Available At This Point

Back to line 94...

In `index.js` we have two helper functions: `validateTarget` and `getFinalTarget`.

Basically what happens is that when a query parameter is passed and where that parameter name is `target`, the code would attempt to internally route to it.

Therefore, if you update the URL to go to the following resource, it should work: `/index.html?target=/site1/page1`.

Basically what happens is:

1. The `index.html` page loads
2. The browser loads the JavaScript (the ReactJS site)
3. The JavaScript executes
4. By the time the code in line 94 is reached, the query string is interpreted and validated
    1. A valid target would then cause the Router to route to that resource - in this case, the `Page1` component is rendered, as defined in `site1page1.js`.

So, if you update/edit the bookmark, that will now work properly as well.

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

## React Bundle Size Challenges and Code Splitting

I discovered that your entire ReactJS application is loaded by the browser when the `index.html` page loads. This is find for smaller sites. However, large complex sites would lead to enormous JavaScript files that may be slow to load and leave the user frustrated. Basically it leads to a bad user experience.

The solution to this is something known as [code splitting](https://reactjs.org/docs/code-splitting.html) which is very well explained in the linked page from the official ReactJS documentation.

# References

TO DO
