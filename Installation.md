# Installation instructions for bunq2ittt

## Step 1. Install python

In order to run bunq2ifttt locally as well (which is recommended to setup callbacks without putting your full access API key in the cloud - see Security), you need python 3.6 or higher installed.

### Windows
Windows doesn't come with python. You can download an installer from https://www.python.org/downloads/. 
Make sure you take the latest version (3.x.y). 
It is also recommended to select the option 'Add Python 3.x to PATH' to save yourself the trouble of specifying the full path of the python executable every time you run it.

Once installed, you should be able to run the following command in a command prompt:

    C:\Users\yourname>python --version

The answer should be something like:

    Python 3.7.3

### macOS
Python is available on macOS by default, however until now it is only python 2.7 which is installed.

To install python 3 you have at least two options:
- Use an installer from https://www.python.org/downloads/.
- Use [homebrew](https://brew.sh/) and run `brew install python`

If python 3 is installed, the following command should give the version number:

    python3 --version

### Unix/Linux

On most unix/linux based machines, python is usually already installed. However, even though python 3 is now the standard, there are still many systems where python 2 is the default. To check if you have python installed, run the following command from a command line:

    python --version

If that gives an answer with version 3.6 or higher, then you are all set.
Sometimes python 2 and python 3 are installed, but python 2 is the default. In that case you can try the following command:

    python3 --version

If python3 is not the default: don't worry, you can easily circumvent this by using virtualenv.


## Step 2. Install a virtual environment

It is good practice to install a separate python environment for each project, so any installed packages do not conflict with those of other projects. (Note, we use the built-in 'venv' package in python 3 here, feel free to use [Virtualenv]() instead)

To create a virtual environment called in a directory 'env' in the current directory, run the following command:

    python3 -m venv env

Note 1: it is recommended to run the above command in the directory where you downloaded the source code, so your environment is kept with your project

Note 2: in some cases this would be `python -m venv env`, but make sure python 3 is the default python installation.

To run the environment, on Windows you run:

    env\Scripts\activate

on macOS/Linux/Unix:

    . env/bin/activate

(don't forget the dot+space at the start)

Your prompt then changes, on Windows to something like:

    (env) C:\Users\yourname\projects\bunq2ifttt>

And on macOS/Linux/Unix:

    (env) yourname@host:~/projects/bunq2ifttt $


## Step 3. Check if you can run bunq2ifttt locally

Now, in order to see if your python environment is installed correctly, run the following commands in your bunq2ifttt project directory:

    cd app
    python main.py

You should see something like:

    (env) C:\Users\yourname\projects\bunq2ifttt>cd app`

    (env) C:\Users\yourname\projects\bunq2ifttt\app>python main.py`
     * Serving Flask app "main" (lazy loading)`
     * Environment: production`
       WARNING: Do not use the development server in a production environment.`
       Use a production WSGI server instead.`
     * Debug mode: on`
     * Restarting with stat`
     * Debugger is active!`
     * Debugger PIN: 161-841-613`
     * Running on http://localhost:18000/ (Press CTRL+C to quit)`

Now go with your webbrowser to http://localhost:18000/ and check if you see a bunq2ifttt logo and a box to enter a password. 

If you do succeed, well done!
If not, check you followed all the instructions correctly, google any error messages you get in any of the steps, or ask on bunq together!


## Step 4. Create a google project

In this installation instruction, we will assume you will deploy the solution to the google cloud. It is possible as well to run it yourself or with another cloud provider. See [TODO] for more information.

To create a project, go to the following page and click on 'Create project': https://console.cloud.google.com/cloud-resource-manager

Choose any project name you like, but keep in mind that if the project name already exists, your project id - which will be used e.g. in the URL of your installation - will have six random digits appended to it.

![Screenshot of the create project page](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/google_create_project.png)


## Step 5. Install the Google Cloud SDK

Please download and install the google cloud SDK for your platform from: https://cloud.google.com/sdk/

The 'google init' command should run if you select the default options during installation, otherwise you can also run it manually:

    gcloud init

This command first lets you login to your google account, and then let's you select a project. Choose the project you created in the previous step.


## Step 6. Install bunq2ifttt in the google appengine cloud

Next, you need to create an App Engine application for your project. This is done through the following command:

    gcloud app create --region europe-west2

This should give an output similar to:

    You are creating an app for project [your-project-id].
    WARNING: Creating an App Engine application for a project is irreversible and the region
    cannot be changed. More information about regions is at
    <https://cloud.google.com/appengine/docs/locations>.

    Creating App Engine application in project [your-project-id] and region [europe-west2]....done.
    Success! The app is now created. Please use `gcloud app deploy` to deploy your first app.`

Then to deploy the app, using the following two commands:

    gcloud app deploy app
    gcloud app deploy app/cron.yaml

(Don't forget the second line, this cleans up the database periodically)

The output should look something like:

    (env) C:\Users\yourname\projects\bunq2iftttt>gcloud app deploy app
    Services to deploy:

    descriptor:      [C:\Users\yourname\projects\bunq2ifttt\app\app.yaml]
    source:          [C:\Users\yourname\projects\bunq2ifttt\app]
    target project:  [your-project-id]
    target service:  [default]
    target version:  [20190524t214247]
    target url:      [https://your-project-id.appspot.com]

    Do you want to continue (Y/n)?  y

    Beginning deployment of service [default]...
    #============================================================#
    #= Uploading 16 files to Google Cloud Storage               =#
    #============================================================#
    File upload done.
    Updating service [default]...done.
    Setting traffic split for service [default]...done.
    Deployed service [default] to [https://your-project-id.appspot.com]

    You can stream logs from the command line by running:
      $ gcloud app logs tail -s default

    To view your application in the web browser run:
      $ gcloud app browse

    (env) C:\Users\yourname\projects\bunq2ifttt>gcloud app deploy app/cron.yaml
    Configurations to update:

    descriptor:      [C:\Users\yourname\projects\bunq2ifttt\app\cron.yaml]
    type:            [cron jobs]
    target project:  [your-project-id]

    Do you want to continue (Y/n)?  y

    Updating config [cron]...done.

    Cron jobs have been updated.

    Visit the Cloud Platform Console Task Queues page to view your queues and cron jobs.
    https://console.cloud.google.com/appengine/taskqueues/cron?project=your-project-id`


## Step 7. Check if it runs successfully

Finally, to check if it is working, go to https://your-project-id.appspot.com 
(replacing 'your-project-id' with the one you chose when you created the project)

The result should look something like:
![bunq2ifttt login page](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/service_login.png)