To start using Navigation library in your project you should do the following steps.

##### Step 1
Register on http://locations.navigine.test.kontakt.io, create a location and get your personal security key in the profile (it has the form 16 hexadecimal digits: `XXXX-XXXX-XXXX-XXXX`).

##### Step 2
Download [framework](../tree/main/Frameworks/) , unzip it and add it to the your project.

##### Step 3
Set your user hash and server and get instance of PIPS SDK:

```Swift
// Set user hash and server before getting the instance of [[PIPSSdk|class-PIPSSdk]]

var mPIPSSdk: PIPSSdk?

PIPSSdk.setUserHash(mUserHash) // your user hash from the server
PIPSSdk.setServer(mLocationServer) // your server url (by default `https://ips.navigine.test.kontakt.io`)
mPIPSSdk = PIPSSdk.getInstance()
```

##### Step 4

Get instance of [[PIPSLocationManager|class-PIPSLocationManager]], set [[PIPSLocationListener|class-PIPSLocationListener]]and download a location archive from the server using the following (or similar) code:

```Swift
var mLocationManager = mPIPSSdk?.getLocationManager()
mLocationManager.add(self)
mLocationManager.setLocation(/* your location id */)

...

extension YourControllerClass: PIPSLocationListener {
    func onLocationLoaded(_ location: PIPSLocation?) {
        // do smth with location
    }

    func onDownloadProgress(_ received: Int32, total: Int32) {
        // do smth with download progress
    }

    func onLocationFailed(_ error: Error?) {
        // do smth with error
    }
}

```

##### Step 5
If location archive was successfully loaded you can start navigation (see [[PIPSNavigationManager|Class-PIPSNavigationManager]] for details). You can set the [[PIPSLocationView|Class-PIPSLocationView]] and it will display your position, or you can use [[PIPSNavigationManager|Class-PIPSNavigationManager]] and get updates about your position through [[PIPSPositionListener|Class-PIPSPositionListener]].

```Swift
var mNavigationManager = mPIPSSdk?.getNavigationManager()
mNavigationManager.add(self)

...

extension YourControllerClass: PIPSPositionListener {
    func onPositionUpdated(_ position: PIPSPosition) {
        // do smth with position
    }

    func onPositionError(_ error: Error?) {
        // do smth with error
    }
}
```
