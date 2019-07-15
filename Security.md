## Before you start: 2FA

As a first security precaution, it is advised to setup 2 factor authentication for your IFTTT and google accounts. For more info see:
* [IFTTT two-step verification](https://help.ifttt.com/hc/en-us/articles/115010193007-How-do-I-use-two-step-verification-on-my-account-)
* [Google 2-step verification](https://www.google.com/landing/2step/)

If you use another cloud provider for hosting bunq2IFTTT instead of Google App Engine, setup 2 factor authentication/verification according to your cloud provider's documentation. If they do not support it, consider switching to another provider that cares more about security!


## Which security model do I choose for bunq2IFTTT?

Depending on which triggers and actions you need, the following table list which security model supports which triggers and actions:

|Setup                                  |mutation|balance|request|internal payment|draft payment|external payment|change card account|
|:--------------------------------------|:------:|:-----:|:-----:|:--------------:|:-----------:|:--------------:|:-------------------:
|master: nothing, slave: API key        |  yes   |  yes  |  yes  |       --       |     --      |       --       |         --          |
|master: OAuth, no slave                |  --    |  --   |  --   |       yes      |     yes     |       --       |         yes         |
|master: OAuth, slave: API key          |  yes   |  yes  |  yes  |       yes      |     yes     |       --       |         yes         |
|master: API key, no slave **(DANGER!)**|  yes   |  yes  |  yes  |       yes      |     yes     |       yes      |         yes         |

You can also use the following decision flowchart to see which model you should choose. Note that you can always change the security model later, so if you don't need a certain trigger/action yet, simply answer 'no' now.

![security model decision flowchart](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/security_decision.png)

A note on external payments: allowing bunq2IFTTT to directly make external payments is **very dangerous**. Not only can someone with access to your IFTTT account make any payments he/she wants, also if someone has access to your google account, he/she can find the IFTTT key and use it to get full access to all your accounts and other functions!

Instead, consider using internal payments for payments between your accounts and/or draft payments (which you need to approve in the bunq app). Both of these only need OAuth level security, which means that if your IFTTT or Google account is hacked you don't loose any money.

Also note that external payments are disabled by default, see [[Configure external payment action]] and need a source code change to enable it. This is however merely a precaution, because if you use the API key in your master instance, you are still at risk to loose all your money if your API key gets compromised, even if this function is still disabled or only enabled for select accounts!

## How does master/slave mode work?

If your security model contains a master and a slave, here it how it works:

Because callbacks can only be set with an API key, but is not needed to receive callbacks or to initiate internal and draft payments, it is good security practice to not put your API key in your main (master) instance of bunq2IFTTT. Instead you create a second (slave) installation (e.g. on your own PC) where you use an API key to set the callbacks to the main instance.

How this works is shown in the following picture:

![master/slave security model](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/security_model.png)

The following steps are followed:
1. Once the API key is loaded, the local instance retrieves a list of accounts
2. Via the webinterface on the local instance you set callbacks for mutations and/or requests on individual accounts
3. The local instance sends the account information to the master instance
4. Bunq sends any callbacks to your master instance, without the need for any credentials in your master instance


## Delete your database from the slave after you're done!

Once you are done setting the callbacks, the safest approach is to delete your API key in your slave instance. To do this, delete the `db` directory in your bunq2IFTTT `app` directory.

Note: you cannot delete the API key in the bunq app, as this removes the callbacks. But if you delete your local copy, and make sure there are no backups lying around, you are safe against someone abusing this key. If you need to change your callbacks later, you can always remove the old API key in the bunq app, generate a new API key and set all callbacks again.
