# WSDOT iOS App Wiki

The WSDOT mobile app contains traffic and travel info for the state of Washington. It includes statewide traffic cameras, travel alerts, mountain pass reports, ferry schedules and bulletins, Vessel Watch, and northbound Canadian border wait times. It is published on the [App Store](https://apps.apple.com/us/app/wsdot/id387209224) through [App Store Connect](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwjf84TY0KbwAhXfHzQIHVQRBfgQFjAAegQIAxAE&url=https%3A%2F%2Fappstoreconnect.apple.com%2F&usg=AOvVaw2KfQQ_UQxTqT8kU8j8NBSn). 

The app is written with Swift 5 using the latest version of Xcode. Dependency management with [Cocoapods](https://guides.cocoapods.org/using/getting-started.html) (v1.16.2). 


## Getting Started

Nothing out of the ordinary for most iOS projects.

* Make sure you have the latest version of MacOS and Xcode.
* Set up your developer profile within Xcode.
* Install Cocoapods.
* Clone project and run `pod install` in the main project folder to install dependencies.
* Open the WSDOT.xcworkspace project in Xcode to get the CocoaPods workspace.

#### API Keys
You will need a copy of a WSDOT API Key, as well as an ad unit ID (for advertising). These keys will go in a secret config file named `Secrets.plist`. ⚠️ DO NOT COMMIT THIS FILE.

This project also uses Firebase and various other Google libraries, for example Google Maps. You will also need to download a copy of the `GoogleService-Info.plist` from the [Firebase Console](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&ved=2ahUKEwjckvuZz6bwAhXyN30KHYpbD7cQFjAAegQIAhAE&url=https%3A%2F%2Fconsole.firebase.google.com%2F&usg=AOvVaw2FZlXJ-vssrAqr1uc6tr-x). This file should also be kept out of the repo. 

All of the API keys can be accessed in the app using the [ApiKeys.swift](https://github.com/WSDOT/wsdot-ios-app/blob/master/wsdot/ApiKeys.swift) class.




