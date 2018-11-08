Thanks to modern technologies, we now have two approaches to update the Bappo app:

1. Big changes are via App Store/Google Play Store - relating to **Public Version**
2. Everyday changes are via Codepush (the silent updates happening behind Splash Screen) - relating to **Codepush Version**

## Public Version
This is the version number we use in Apple/Google Store. It only increases when we make serious changes to the app. Users have to click `Update` from app store/testflight/testfairy.

It's shown in `About` page as `App Version`:
![](https://s3.amazonaws.com/bappodummy/WechatIMG14.jpeg)

## Codepush Version
This number is only for technical purpose, to keep track of which development version you're using.
![](https://s3.amazonaws.com/bappodummy/WechatIMG15.jpeg)

It's shown after you clicking `App Version` 7 times. Most of the time you don't even need to know it. If you feel you might on an old version, please provide this number to Stanley or William to verify.

## What does a normal user need to know?
Bappo relies on codepush to fast and silently deliver updates everyday. However, codepush only works when the user's app is on the newest Public version.

Therefore, a normal user only needs to make sure his/her app is up-to-date with App Store/Google Store, and Codepush will do the rest. Otherwise, a blue banner would appear in the middle of the app saying `An update for Bappo is available. Please download to enjoy the latest features.`

