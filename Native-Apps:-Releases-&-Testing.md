## Apple App Store Connect - iOS

### Release a Test version

1) Merge the new PR into `main` and wait for the pipeline to be completed

*For regular Test Releases you are done! The following steps are 
only necessary for "External Testing":*

2) Go to https://appstoreconnect.apple.com/apps
3) Open your app and then `TestFlight`
4) Open a group under "External Testing"
5) Click the + near "Builds" 
6) Choose the newest build and click "Add"

### Invite new Testers

We use "Public Link" as Tester Management method, that is, you can 
copy the link on the `TestFlight` page and send it to whoever you want
to invite him for Beta testing. Therefore, we do not need to collect
and update Email addresses for iOS application testing.

1) Go to https://appstoreconnect.apple.com/apps
2) Open your app and then `TestFlight`
3) Copy/paste the link under "Tester Management > Public Link"


## Google Play Store - Android