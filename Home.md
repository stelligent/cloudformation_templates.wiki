Welcome to the cloudformation_templates wiki!


### Publishing CloudFormation templates

* Create a new folder in this [repo](https://github.com/stelligent/cloudformation_templates/tree/master). For example, if you're creating a lab, create a new folder under [labs](https://github.com/stelligent/cloudformation_templates/tree/master/labs).
* Upload the template(s) to S3. For example: https://s3.amazonaws.com/stelligent-public/cloudformation-templates/github/labs/containers/docker/build/ecs-jenkins.json
* Upload the image you downloaded from [CloudFormation Designer](http://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/working-with-templates-cfn-designer.html) to S3. For example: https://s3.amazonaws.com/stelligent-public/media/cloudformation-diagrams/ecs-jenkins.jpg.
* Create a new section in the CloudFormation Templates [README](https://github.com/stelligent/cloudformation_templates). For example, see [Containerized CI Solutions in AWS: Jenkins in ECS Lab](https://github.com/stelligent/cloudformation_templates#containerized-ci-solutions-in-aws-jenkins-in-ecs-lab). This will include a brief description, create details, launch stack button, design thumbnail/link, video link, and command-line options.
* If posting a blog, make a pull request at https://github.com/aws/aws-week-in-review


