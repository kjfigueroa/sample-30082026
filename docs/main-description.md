# The purpose

The purpose of this project is: Create and Control a CI/CD Pipeline Using AWS DevOps Tools

- The infrastructure required for the application to run was provisioned in two AWS Regions. 

- Along with the application source, an `appspec.yml` file and supporting scripts have been created and provided with the code.

- A *Lambda function* has been created. When invoked, it checks some text on a webpage. 

The pipeline will be created using *AWS CodeDeploy* and *AWS CodePipeline* in the following steps:

1. *AWS CodeDeploy* is configured with specifics about each deployment Region. 
*CodeDeploy* is the continuous deployment service that installs the application on the infrastructure.

2. *AWS CodePipeline* uses the configured services to create a pipeline that deploys the web app to the designated environment. First, a two stage pipeline is created that automatically deploys the web app to *Region 1*. Then, we add an approval stage and a second deployment stage to deploy the app to *Region 2*. The updated pipeline automatically deploys code changes to *Region 1*, but requires a manual approval before deploying to *Region 2*. 

3. Finally, I will configure a Lambda function to automatically check the deployment rather than relying on a manual check.

# The Service Referenced Are (*or should be*):

- Amazon EC2 instances running Amazon Linux are used as the cloud compute where the application will be deployed.

- AWS CloudFormation was used prior to the demo, to create the infrastructure and supporting resources for the demo application environment.

- GitHub is used as the code repository.

- AWS CodeDeploy is used to deploy the demo application package to Amazon EC2 instances across two AWS Regions. 

- AWS CodePipeline is used to orchestrate the phases of the CI/CD pipeline. The pipeline automatically starts when source changes are submitted to the repository.

- AWS CloudShell is used to illustrate how editing code and pushing the updates to the GitHub repository starts the pipeline.
