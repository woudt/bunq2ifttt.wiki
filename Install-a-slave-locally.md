If from the [[Security]] page it follows that you need to run a slave locally, this page contains the instructions to do so.

**Warning:** the installation shown below is only for incidental use as a slave and is insecure as it uses a webserver that is not suitable for production. If you want to use your local installation as a master, see one of the self-hosting solutions on [the Flask site](http://flask.pocoo.org/docs/1.0/deploying/#deployment)
 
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


## Step 3. Install dependencies

To install the libraries you need, run the following command:

    pip install -r app/requirements.txt

Also, again please make sure you have python 3.6 or higher installed, as bunq2IFTTT relies on some internal libraries within python itself that are not available in lower versions.

## Step 4. Check if you can run bunq2ifttt locally

Now, in order to see if your python environment is installed correctly, run the following commands in your bunq2ifttt project directory:

    cd app
    python main.py

You should see something like:

    (env) C:\Users\yourname\projects\bunq2ifttt>cd app

    (env) C:\Users\yourname\projects\bunq2ifttt\app>python main.py
     * Serving Flask app "main" (lazy loading)
     * Environment: production
       WARNING: Do not use the development server in a production environment.
       Use a production WSGI server instead.
     * Debug mode: on
     * Restarting with stat
     * Debugger is active!
     * Debugger PIN: 161-841-613
     * Running on http://localhost:18000/ (Press CTRL+C to quit)

Now go with your webbrowser to http://localhost:18000/ and check if you see a bunq2ifttt logo and a box to enter a password. 

If you do succeed, well done!
If not, check you followed all the instructions correctly, google any error messages you get in any of the steps, or ask on bunq together!

