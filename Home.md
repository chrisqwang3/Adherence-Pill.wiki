Welcome to the Adherence-Pill wiki!
https://www.dropbox.com/sh/ziorunv9znhunv8/AACLvn_WQe_d54TW3TPHcmH0a?dl=0

View the database:
https://secure-hamlet-72475.herokuapp.com/apps/AdherencePillProject/browser/Bottle


Document(Mobile SDK)
https://docs.zentri.com/mobile/sdk/latest/android/com/zentri/zentri-ble-command/ZentriOSBLEManager


https://docs.zentri.com/zentrios/s/latest/ble/serial-interface

### Run in the background:
Get the list of user's device(maybe store in the database) 

Try connect to these device every 1 hour. Use the combination of alarm manager and intentservice

Pass the current scanned device list and compare with the database's list 

Connect and retrieve the information of the devices. 

### Things About Android

IntentFilter: To deal with different intent and make response 

http://stackoverflow.com/questions/31291498/java-lang-string-android-content-context-getpackagename-on-a-null-object-ref

Why do we need the broadcast receiver?? Because zentri tru connect is a service, and if we need to call it from the UI (mainactivity) we need to receive the response send back from the truconnect service

https://dhimitraq.wordpress.com/2012/11/27/using-intentservice-with-alarmmanager-to-schedule-alarms/

Using Callback you can notify another Class of an asynchronous action that has completed with success or error.

Does the broadcastreceiver always work on UI?:
http://stackoverflow.com/questions/5674518/does-broadcastreceiver-onreceive-always-run-in-the-ui-thread

How to get notification of whether the device is connected or not if I switch to another activity??

How to use the broadcastreceiver across different activities??
- We could provide an abstract class that contains a broadcast receiver and make all other activities extend the abstract class (I don't think it's doable since it's very complex)
- Register the receiver not within the activity. 

The device seems to be connected but the service seems to keep on running!! How to use the alarm manager just to start the service and then stop the service and then start again for an hour??

Need to seperate the broadcast receiver class and thus could perform the following commands once connected to the device

ShowToast from service:
http://stackoverflow.com/questions/12730675/show-toast-at-current-activity-from-service

So the manager could connect to one device at a time?


Local To check network... and upload

The backend
https://www.quora.com/How-do-you-build-the-backend-server-for-mobile-apps

So everytime we connect a bottle, we need to set the time?? The bottle remembers the time itself? Do we need to update the time in our database to reveal the time information

### We need to adjust the broadcast receiver class, to make it usable across classes instead of bound with the main activity 

pause between the action!!!