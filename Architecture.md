The WSDOT iOS app using a Model–View–Presenter (MVP) architecture.

The majority of screens in the app are created using a ViewController (Presenter), Storyboard (View) and Store (Model). The Store files ([example](https://github.com/WSDOT/wsdot-ios-app/blob/master/wsdot/FerryRealmStore.swift)) handle downloading data from the server and saving it to the local [Realm](https://realm.i) database. 