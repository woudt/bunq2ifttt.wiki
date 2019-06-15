## 1. Prerequisites

To see how to install bunq2IFTTT, see [[Installation]].

Your IFTTT service must be configured before you configure bunq2IFTTT. 
If you haven't already done so, please go to [[Configure IFTTT service]]. 
You need the IFTTT Service Key for the next step.


## 2. Setup password

On first login, you will be presented with a screen to enter a password 
( [screenshot](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/service_login.png) )

Choose any password you want, after the first login it will be stored in the
database and can be used for subsequent logins.

You will be presented with a screen where you can enter the IFTTT service key
and API/OAuth keys: 
[screenshot](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/service_first.png)


## 3. Setup IFTTT service key

Next, you need to enter the IFTTT service key. It can be found in
[IFTTT platform](https://platform.ifttt.com) on the API -> General page. 
It is a string of 64 random letters and numbers.


## 4. Configure bunq access

It is assumed that you have read the [[Security]] page, and know what access
level you need to setup.

### 4.1 Setup using OAuth

If you need the 'internal payment' action or the 'draft payment' action on your
master instance, you need to setup an OAuth key. You can skip this step if you
only need mutation/balance/request triggers, as these will be set from your
slave.

First open the bunq app, and go to your profile:
1. Click on the **Security & Settings** option 
   [ [screenshot](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/mobile_settings_profile.jpg) ]
2. On the Security & Settings page, select the **Developers** option
   [ [screenshot](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/mobile_settings_security.jpg) ]
3. On the Developers page, select the **OAuth** option
   [ [screenshot](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/mobile_settings_developers.jpg) ]
4. On the OAuth page, click **Add redirect URL**
   [ [screenshot](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/mobile_oauth.jpg) ],
5. Enter the redirect URL here, which is the full URL to your bunq2IFTTT master
   instance, followed by `/auth`
   [ [screenshot](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/mobile_oauth_redirect.jpg) ]
6. Once you are done and the redirect URL is added, you can click on 
   **Show client details**. Select the option to copy it to your clipboard.
   [ [screenshot](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/mobile_oauth_done.jpg) ]

Next, open bunq2IFTTT on your mobile device:
1. Enter your password
   [ [screenshot](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/mobile_web_login.jpg) ]
2. On the resulting screen, paste the client details you copied from the bunq
   app above. The text should look like 'Client ID: xxx_64_random_characters_xxx
   Client Secret: xxx_64_random_characters_xxx`
   [ [screenshot](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/mobile_web_oauth.jpg) ]
3. On the following page, make sure the displayed redirect URL, is the same
   that you entered in step 5 above. If yes click the link, otherwise go back
   to the bunq app and change the redirect URL.
   [ [screenshot](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/mobile_app_redirect.jpg) ]
4. Your browser will try to open the bunq app, click ok and then login to the
   bunq app
   [ [screenshot](https://github.com/woudt/bunq2ifttt/blob/master/media/mobile_web_bunq.jpg) ]
5. You are now asked to approve the connection. As this is your OAuth key, it 
   will show your own name. Click on **Accept**.
   [ [screenshot](https://github.com/woudt/bunq2ifttt/blob/master/media/mobile_web_approve.jpg) ]
6. You will now go back to bunq2IFTTT. If all went well, a green message is 
   shown to indicate success.
   [ [screenshot](https://github.com/woudt/bunq2ifttt/blob/master/media/mobile_web_complete2.jpg) ]

### 4.2 Setup a slave

If you need to setup mutation, balance or request triggers, you need to
instruct bunq to put callbacks in place to your master instance. You do this
using a locally installed slave instance. See [[Install a slave locally]].

Note that you don't need a slave if you're only using payments.

To switch to slave mode, you first need to setup your local instance with an
API key.

### 4.3 Setup using API key

First open the bunq app, and go to your profile:
1. Click on the **Security & Settings** option 
   [ [screenshot](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/mobile_settings_profile.jpg) ]
2. On the Security & Settings page, select the **Developers** option
   [ [screenshot](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/mobile_settings_security.jpg) ]
3. On the Developers page, select the **API keys** option
   [ [screenshot](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/mobile_settings_developers.jpg) ]
4. On the API keys page, click **Add API key**
   [ [screenshot](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/mobile_apikey.jpg) ],
5. A warning is presented, click **Proceed**
   [ [screenshot](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/mobile_apikey_proceed.jpg) ]
6. On the next page, click **Reveal API key**. 
   Select the option to copy it to your clipboard.
   [ [screenshot](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/mobile_apikey_reveal.jpg) ]

Next, open bunq2IFTTT on your mobile device. You will need to find the IP
address of the machine you installed it on, e.g. http://192.168.1.2:18000/
Once you found it:
1. Enter your password
2. On the resulting screen, paste the API key you copied from the bunq
   app above. The text should look like 64 random characters.
3. Click **Submit** and if all goes well, you are done!

### 4.4 Configure slave mode

Now, in bunq2IFTTT you will have the option **Switch to slave mode**, click it.

You must then enter the URL of your master instance, e.g. 
`https://yourprojectid.appspot.com/`

Once that is done, you can set mutation/balance callbacks and request callbacks
for your accounts. Note that the mutation and balance triggers share a common
callback, so you only need to set it once per account.

## 5. Next step

Now you can configure the triggers and actions you need. Go to [[Configure]] 
for a list of possible triggers and actions and to see the configuration 
instructions.