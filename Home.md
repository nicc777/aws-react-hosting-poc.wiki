# About this project

This project is a collection of artifacts you can re-use to host one or two [ReactJS](https://reactjs.org/) sites on [the AWS Cloud](https://aws.amazon.com/) using [serverless](https://martinfowler.com/articles/serverless.html) concepts.

# What you need to try out the examples

If you would like to deploy these examples yourself, you would need the following:

* An AWS Account
* Access to a PC/Laptop with the following installed:
  * Modern web browser with development tools - try [Firefox](https://www.mozilla.org/en-US/firefox/new/), [Chrome](https://www.google.com/chrome/) or [Edge](https://www.microsoft.com/en-us/edge)
  * A Terminal or Console. Windows users can try [Windows Terminal](https://docs.microsoft.com/en-us/windows/terminal/get-started). Linux and Mac users can use whatever terminal shipped with the OS.
  * Install the latest version of [NodeJS](https://nodejs.org/en/)
  * [Optional] [Git](https://git-scm.com/) to allow you to clone  this repository. You could also just download all the artifacts as a ZIP file
  * [Optional] A [ZIP](https://en.wikipedia.org/wiki/ZIP_(file_format)) utility, should you which to create your own ZIP files for the AWS Lambda Functions. Most modern Operating Systems come with a ZIP utility already installed. Refer to your Operating System documentation for usage instructions.
  * [Optional] A decent IDE like [Visual Studio Code](https://code.visualstudio.com/)
* Prior experience with [ReactJS](https://reactjs.org/) will also go a long way to understand the discussions.

# Costs

The examples in this demonstration project should be able to fall within the [AWS Free Tier](https://aws.amazon.com/free/webapps/) serverless hosting model. However, there are no explicit expectation from myself that you will be able to host these examples for free as there are many variables to consider, including your current AWS hosting and changing AWS policies regarding free tier usage to name a couple of examples. However, whatever costs you may incur should be really minimal. To prevent any unexpected costs, you should delete all resources after you have completed the experimentation in your own account.

# Security

This project and proof of concept is not production ready. Please refer to the following resources to get a better understanding of security on the related tools used in this proof of concept:

* [AWS Security](https://aws.amazon.com/security/) home page
* [AWS Well-Architected Framework](https://aws.amazon.com/architecture/well-architected/)
* [Snyk](https://snyk.io/) - If you clone this repository, consider a tool like `Snyk` for free vulnerability scanning of your code
  * [Snyk 10 React Security Best Practices](https://snyk.io/blog/10-react-security-best-practices/) is another great resource to start to learn more about security and ReactJS
* Watch out for any security advisories regarding AWS and ReactJS

**_IMPORTANT_**: Use this proof of concept at your own risk. It is supposed to be experimental code. Some elements of the experiment require the resources to be exposed to the Internet. You must understand the risk of this before you continue. It is highly advisable to delete all the created resources as soon as possible after you have done experimenting in order to prevent prolonged exposure to potential attacks on your infrastructure.

Running the AWS commands require an IAM user with API keys. For this demo, I use a single IAM user called `personal-cloudformation-admin-user`. This user belongs to groups with policies attached to allow it to create all resources. The exact configuration is beyond the scope of this guide, but you could temporarily create a `AdminGroup` group with the `arn:aws:iam::aws:policy/AdministratorAccess` policy attached. If you do this, it is highly recommended that you remove the policy from the group after you are done. 

# Contributions

If you would like to suggest a change or enhancement, please create a [Pull Request](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/about-pull-requests)
