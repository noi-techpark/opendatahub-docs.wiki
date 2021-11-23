# Preparation on the Apple App Store Connect

*We use the NOI Community App as an example throughout this tutorial, which has an App Name called `NOI Community App` and a App ID `it.bz.noi.community`...*

- Go to https://appstoreconnect.apple.com
- Login with your Apple account (should be connected to an Admin role)
- Go to "My Apps" and click the + sign
  - The Bundle ID should be a reverse package name, for example: `it.bz.noi.community`
- Activate the internal testing track by adding some testers
- Fill in additional needed information for that inside "Test Information"

# Prepare secrets on GitHub

Create secrets under [GitHub>Settings>Secrets](https://github.com/noi-techpark/it.bz.noi.community.ios/settings/secrets/actions) (choose your repository):

- `APPLEID_PASSWORD`
- `APPLEID_USERNAME`
- `GOOGLE_SERVICE_INFO_PLIST`
- `IOS_KEY_PASSPHRASE`

Some information can be found on [this blog](
https://engineering.talkdesk.com/test-and-deploy-an-ios-app-with-github-actions-44de9a7dcef6).

## Create a new Certificate

When inside https://developer.apple.com/account/resources/certificates/list
go to "Certificates" and click on + as seen in the [Apple Developer Docs](https://developer.apple.com/account/resources/certificates/add).

1) Create a Signing Request (CSR) (this tutorial assumes you do not have a Mac):
   See [some openSSL examples](https://www.openssl.org/docs/man1.1.1/man1/openssl-req.html#EXAMPLES) and this [StackOverflow post](https://stackoverflow.com/questions/9471380/create-csr-using-existing-private-key) to get an idea how to do it

2) Create a private key and then generate a certificate request from it:
   ```sh
   mkdir apple-keys
   cd apple-keys
   openssl req -newkey rsa:2048 -keyout it.bz.noi.community.ios.key.pem -out 
   it.bz.noi.community.ios.req.pem
   ```

   WARNING: Upload the .req.pem file not your private key .key.pem!
   Finally Download your .cer certificate

3) Go to profiles, create your App Store provisioning profile with the certificate above and download it

4) Encrypt both with and move them to .github/secrets

   ```sh
   gpg --symmetric --cipher-algo AES256 ios_distribution.cer
   gpg --symmetric --cipher-algo AES256 itbznoicommunity.mobileprovision
   
   mkdir -p .github/secrets
   cp itbznoicommunity.mobileprovision.gpg 
.github/secrets/it.bz.noi.community.mobileprovisioning.gpg
```
