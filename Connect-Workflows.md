###1. First Time User
<!--- 
Comment: To add images in GitHub folder: Open 'GitHub', clone the repository on desktop, add images in the folder on desktop, go back to GitHub and save the uncommitted changes by entering summary & description, click 'commit to master', click 'sync'. Its done.
--->
![alt text](https://github.com/webgility/connect-v1.0/blob/master/images/first-time-user.png "First Time User
")

Once you build an application and integrate it with Connect APIs, your end-user can start using it in a seemless manner.

You can call POST method of [AppUsers API](https://github.com/webgility/connect-v1.0/wiki) to register your end-users and get a unique access token in response for each end-user.

You can now enable the end user to connect to his accounting system by placing this link anywhere in your App: https://connect.webgility.com/order/ConnectToaccounting?AccessToken= [User’s Access Token]

The user will login to his accounting system, grant access to the accounting system and configure Connect sync settings. Please note that the end-user must complete the configuration of sync settings in order to continue.

Once the end-user completes the accounting connection and sync settings configuration, he would be directed back to your Callback URL with the message AccountingSystem=[Accounting system name]&NextStep=ReadyToSync.

###2. Edit Accounting Sync Settings
![alt text](https://github.com/webgility/connect-v1.0/blob/master/images/edit-accounting-system-settings.png "Edit Accounting Sync Settings")

Once an end-user starts accounting sync and retrieving or posting data to his accounting system, he can edit the Sync settings anytime to change his preferences.

You can enable the end user to change his sync settings by placing this link anywhere in your App:
https://connect.webgility.com/order/ConnectToaccounting?AccessToken= [User’s Access Token]

Once the end-user completes updating his sync settings configuration, he would be directed back to your Callback URL with the message AccountingSystem=[Accounting system name]&NextStep=ReadyToSync 

###3. Accounting Sync
![alt text](https://github.com/webgility/connect-v1.0/blob/master/images/accounting-sync.png "Accounting Sync")

Once your end-user starts accounting sync, he can continue retrieving or posting data to his accounting system in a seemless manner.

###4. Accounting Sync History
![alt text](https://github.com/webgility/connect-v1.0/blob/master/images/accounting-sync-history.png "Accounting Sync History")

Once an end-user starts accounting sync and retrieving or posting data to his accounting system, he can anytime see the history of syncs performed.

You can enable the end user to see the accounting sync history by placing this link anywhere in your App:
https://connect.webgility.com/order/AccountingSyncHistory?AccessToken= [User’s Access Token]

Once the end-user completes viewing Accounting sync history, he would be directed back to your Callback URL with the message AccountingSystem=[Accounting system name]&NextStep=ReadyToSync

###5. Change Accounting Company
![alt text](https://github.com/webgility/connect-v1.0/blob/master/images/change-accounting-company.png "Change Accounting Company")

Once an end-user starts accounting sync and retrieving or posting data to his accounting system, he can anytime change the accounting system or accounting company file that he is connected to.

You can enable the end user to change the accounting system or accounting company file by placing this link anywhere in your App:
https://connect.webgility.com/order/ConnectToaccounting?AccessToken= [User’s Access Token]

The user will disconnect his existing accounting system, login to the new accounting system, grant access to the accounting system and configure Connect sync settings. Please note that the end-user must complete the configuration of sync settings in order to continue.

Once the end-user completes the accounting connection and sync settings configuration, he would be directed back to your Callback URL with the message NextStep=ReadyToSync&ResponseMessage =SyncLogReviewed 