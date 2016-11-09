LocalBroadcastManager
InitServiceConnection

Broadcast receivers are the third kind of component. Like services, they only exist in the background and don't interact with you directly. But unlike services, they can't stay running or perform long tasks: they exist to respond to events. And unlike activities and services, more than one broadcast receiver can be started in one go

https://developer.android.com/reference/android/content/BroadcastReceiver.html

ACTION_STRING_DATA_READ ?? 这个是负责瓶子return的东西吗