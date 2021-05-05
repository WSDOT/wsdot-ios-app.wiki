Push Notifications are supported using [Firebase Cloud Messaging](https://firebase.google.com/docs/cloud-messaging).

A service has been set up on the backend that handles sending our internal traffic alerts to the FCM server for distribution to apps. We use [topic messaging](https://firebase.google.com/docs/cloud-messaging/ios/topic-messaging) for push notifications in both apps.