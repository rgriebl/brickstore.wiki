# Appstore api key

https://appstoreconnect.apple.com/access/api

This data static, but it can be regenerated at any time.

<br/>

| GH Secret | Description |
| --- | --- |
| APPSTORE_API_KEY_ISSUER | *UUID* |
| APPSTORE_API_KEY_ID     | *10 character alpha-numeric string* |
| APPSTORE_API_KEY_P8_DATA | `cat ~/.appstoreconnect/private_keys/AuthKey_<key-id>.p8 \| base64 \| pbcopy` |

<br/>

# MacOS code signing

https://developer.apple.com/account/resources/certificates/list

This needs a **Developer ID Application** certificate.
You can generate this locally:

1. Open **Xcode**, Preferences, go to your Apple account, then *Manage Certificates*, then *+* and add an **Apple Developer ID** certificate.

1. Right-click the new certificate, and select *Export*. The password you set here is `MACOS_SIGNING_CERTIFICATE_PASSWORD`.

<br/>

| GH Secret | Description |
| --- | --- |
| MACOS_CODESIGN_IDENTITY            | The *Common name* of the certificate.  This should be static and of the form `Developer ID Application: <Your Name>` |
| MACOS_SIGNING_CERTIFICATE_PASSWORD | *your P12 export password* |
| MACOS_SIGNING_CERTIFICATE_P12_DATA | `cat export.p12 \| base64 \| pbcopy` |

<br/>

# IOS code signing and provisioning profile

The provisioning profile is signed by the certificate, so you have to re-upload both to GitHub
when the certificate expires!

* Certificates: https://developer.apple.com/account/resources/certificates/list
* Provisioning profiles: https://developer.apple.com/account/resources/profiles/list

The certificate expires every year. The simplest way to re-generate
everything is this:

1. Open **Xcode**, Preferences, go to your Apple account, then *Manage Certificates*, then *+* and add an **Apple Distribution** certificate.

1. Right-click the new certificate, and select *Export*. The password you set here is `IOS_SIGNING_CERTIFICATE_PASSWORD`.

1. Now go to https://developer.apple.com/account/resources/profiles/list

   Select your exisiting profile, click *Edit* and bind the new certifcate using the radio button at the bottom. Click *Save*.
   Click *Download* and install the profile locally for **Xcode** to pick it up.

1. Get the UUID of the provisioning profile: 
   
   `cat downloaded.mobileprovision | security cms -D | xpath -q -e '/plist/dict/string[preceding-sibling::key[text() = "UUID"]]/text()'`

<br/>

| GH Secret | Description |
| --- | --- |
| IOS_DEVELOPMENT_TEAM               | *Uxxxxxxxxx* (static, this should never really change) |
| IOS_CODESIGN_IDENTITY              | The *Common name* of the certificate.  This should be static and of the form `Apple Distribution: <Your Name>` |
| IOS_SIGNING_CERTIFICATE_PASSWORD   | *your P12 export password* |
| IOS_SIGNING_CERTIFICATE_P12_DATA   | `cat export.p12 \| base64 \| pbcopy` |
| IOS_PROVISIONING_PROFILE_SPECIFIER | *UUID* (see above) |
| IOS_PROVISIONING_PROFILE_DATA      | `cat downloaded.mobileprovision \| base64 \| pbcopy` |

You can also retrieve the provisioning profiles from your local machine:

The old iOS distribution profiles are in:

`~/Library/MobileDevice/Provisioning\ Profiles/`

The new Apple distribution profiles are in:

`~/Library/Developer/Xcode/UserData/Provisioning\ Profiles/`

You can get the UUID of the newest profile by cd-ing into on of the directories and running:

`for i in $(ls -1t | head -n1); do echo -n $(basename $i .mobileprovision); done`
