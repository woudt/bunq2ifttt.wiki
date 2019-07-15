## Introduction

This is an action that changes the account connected to a particular (physical) card.

## 1. Create new action

In IFTTT platform, go to API -> Actions and click on the New action button. You can then enter the following details:
- **Name:** `bunq change card account` (can be changed to anything you like)
- **Description:** `This action will change the account connected to a particular (physical) card.` (can be changed to anything you like)
- **Verbiage:** Leave empty for now
- **Endpoint:** `bunq_change_card_account` Note: this must match exactly!

See [screenshot](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/ifttt_change_card_account_create.png)

## 2. Create action fields

Once the action is created, you need to add the following action fields:

| Card | [ [screenshot](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/ifttt_change_card_account_card.png) ] |
|:------------------------|:-------|
| *Label:*                | Card |
| *Optional helper text:* | Select the card |
| *Key name:*             | card |
| *Required:*             | yes (This action field is required for Applets to work) |
| *Action field type:*    | Dropdown list / Retrieve list items from my service |
| | |
| **Account** | **[ [screenshot](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/ifttt_change_card_account_account.png) ]** |
| *Label:*                | Account |
| *Optional helper text:* | Select the account |
| *Key name:*             | account |
| *Required:*             | yes (This action field is required for Applets to work) |
| *Action field type:*    | Dropdown list / Retrieve list items from my service |

## 3. Verbiage

Save the page, after which it is possible to add the verbiage using action field ingredients:

    change card {{fields.card.label}} to account {{fields.account.label}}

## 4. Finally

Once you are done, the result should look something like this [screenshot](https://raw.githubusercontent.com/woudt/bunq2ifttt/master/media/ifttt_change_card_account_result.png)

Go to API -> Endpoint tests and click on the 'Begin test' button. In case all results are green: congratulations, you configured the draft payment action correctly! 