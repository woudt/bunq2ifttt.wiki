In these upgrade instructions, we will assume you have deployed the solution to the google cloud. 

## Step 1. Update your repository

There are three options to download the new version:
a. Use the clone or download button, and then click on 'download zip'. Extract de zip somewhere and go to the next step.
b. If you used 'git clone', but no longer have the directory, simply clone it again:

    git clone git@github.com:woudt/bunq2ifttt.git

c. If however you still have the directory, a simpler way to upgrade is to go to the directory and enter:

    git pull origin master

## Step 2. Upgrade bunq2ifttt in the google appengine cloud

Go to the bunq2ifttt directory, and run the following commands, replacing 'your-project-id' with the project id that you chose during installation:

    gcloud config set project your-project-id
    gcloud app deploy app
    gcloud app deploy app/cron.yaml

## Step 3. Done and next steps

