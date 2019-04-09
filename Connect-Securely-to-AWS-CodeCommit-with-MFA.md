The instructions on this page describe how to successfully connect to a CodeCommit repo from your command line using MFA. It assumes you're connecting via HTTPS (i.e. not SSH).

# Prerequisites
1. Ensure you have created temporary credentials from your terminal by following the instructions at [Generating Temporary Credentials](Generating-Temporary-Credentials)
1. Go to your terminal and type `aws s3 ls` to ensure you can access the AWS API using your temporary credentials.

# Generate HTTPS Git credentials via IAM

1. Go to the [IAM Console](https://console.aws.amazon.com/iam/)
1. Select **Users**
1. Find and select your **User name**
1. Click on the **Security credentials** tab
1. Scroll to the _HTTPS Git credentials for AWS CodeCommit_ section
1. Click the **Generate** button and download the credentials locally

![Generating HTTPS creds](https://github.com/stelligent/cloudformation_templates/wiki/img/generating-https-creds-1.png)

# Create a new CodeCommit repo
1. Go to your [AWS console](https://console.aws.amazon.com/) and find the [CodeCommit](https://console.aws.amazon.com/codesuite/codecommit/) service. 
1. Click the **Create repository** button, 
1. Enter a unique _repository name_ and a _description_ and click **Create**. 
1. From the newly created repo, click on the **Create file** button. 
1. Enter some test text. Enter a **File name** (For example, _file.txt_), **Author name**, **Email address**, a **Commit message** and click **Commit changes**.

![Create CodeCommit Repo](https://github.com/stelligent/cloudformation_templates/wiki/img/create-codecommit-repo.png)

# Connect to the CodeCommit repo

1. From your terminal, type:
```
git config --global credential.helper '!aws codecommit credential-helper $@'
git config --global credential.UseHttpPath true
```

1. From the [AWS CodeCommit console](https://console.aws.amazon.com/codecommit/), click **Clone URL** from the repo you just created and select **Clone HTTPS** (This copies the command to your clipboard). 
1. Go back to your terminal and paste (or type) the _git clone_ command. It should look something like `git clone https://git-codecommit.us-east-1.amazonaws.com/v1/repos/codecommit-demo`

More information can be found at [Step 3: Set Up the Credential Helper ](https://docs.aws.amazon.com/codecommit/latest/userguide/setting-up-https-unixes.html#setting-up-https-unixes-credential-helper). Take particular note if you are using the default version of Git on macOS as it stores your credentials in the Keychain Access Utility so you will need to delete these values every time you obtain a new MFA token.

