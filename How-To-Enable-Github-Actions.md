## Introduction

Github actions are now becoming the more considerable choice for CI/CD. In this tutorial, we will set up GitHub actons runner on the Vultr server to take the latest code on a server at every push in the master branch.

## Prerequisites

To perform such a task we need the below prerequisites.

* Virtual Server with root access

## 1. The First Step

First, you need to create a non-root user with the sudoer group and omit password authentication to run sudo commands.

Create a new user and add it to the sudoer group:

    $ adduser user_name
    $ usermod -aG sudo user_name

Now open sudoer file using below command:

    $ visudo

Add this line to the below of the file: 

    <user_name> ALL=(ALL) NOPASSWD: ALL

Note: replace `user_name` with your username that you created in the above command

Now switch to the newly created user:

    su -l user_name

## 2. The Next Step

### Configure repo

Now tell GitHub repo where to run actions when a push is made in a specific branch

* go to settings of the repo
* got to actions on left side
* click on add runner
* select your desired os from the drop-down and follow the steps on a given page

### Simple yml file

Add simple yml script in your local repo `workflows` to grab fresh code.

Note: You can read more about workflows on GitHub documentation

    name: Vultr Deployment

    on:
        push:
            branches:
              - master

    jobs:
        build:
            name: Build
                runs-on: [self-hosted, dev2-server]
            steps:
            - uses: actions/checkout@v2

### Sample code

Now simply add a sample file into your local repo like this one:

    echo 'Hellow World' > README.md


## 3. Last Step
Now commit the change and push them to GitHub repo. goto GitHub actions if it turned into green checkmark then goto your server and check that you have the latest code on the virtual server under the following path

    /path/to/actions-runner/runner-name/_work/repo-name/repo-name

## Conclusion

You have enabled GitHub runner for GitHub actions to perform future of CI/CD.

Now you have the latest code on each push on a master branch. You can configure Apache or NGINX servers to serve your content in production.

### Further steps

You can read about GitHub actions documentation for achieving more meaningful tasks.
