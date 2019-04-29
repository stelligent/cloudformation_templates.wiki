# Publishing CloudFormation templates with a Launch Stack button

In this section, you learn where to upload CloudFormation templates so that you can use them publicly via a Launch Stack button or other. There is a CodePipeline that runs in Stelligent's production account that copies all files in this repo to an S3 bucket set to **public-read**.

1. Create a new folder in this [repo](https://github.com/stelligent/cloudformation_templates/tree/master) or commit files to an existing folder if a similar topic. For example, if you're creating a lab, create a new folder under [labs](https://github.com/stelligent/cloudformation_templates/tree/master/labs).
1. Commit your CloudFormation template files to the existing/new folder in this GitHub repo

# Creating a cloudformation_templates panel  

1. Create a new folder in this [repo](https://github.com/stelligent/cloudformation_templates/tree/master) or commit files to an existing folder if a similar topic. For example, if you're creating a lab, create a new folder under [labs](https://github.com/stelligent/cloudformation_templates/tree/master/labs).
1. Refer to the previously committed CloudFormation template file
1. Upload the image you downloaded from [CloudFormation Designer](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/working-with-templates-cfn-designer.html) to S3. For example: `https://s3.amazonaws.com/stelligent-public/media/cloudformation-diagrams/ecs-jenkins.jpg`.
1. Create a new section in the CloudFormation Templates [README](https://github.com/stelligent/cloudformation_templates). For example, see [Containerized CI Solutions in AWS: Jenkins in ECS Lab](https://github.com/stelligent/cloudformation_templates#containerized-ci-solutions-in-aws-jenkins-in-ecs-lab). This will include a brief description, create details, launch stack button, design thumbnail/link, video link, and command-line options.


