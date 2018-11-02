
# Getting started with ADXLibrary
In order to get started, please send a registration request to <join@adxcorp.kr>

## 0) Latest ADXLibrary

    Version : 1.5.5

    Release Date : 2018/09/11

## 1) Using Cocoapods

### Podfile
#### - ADXLibrary
      pod 'ADXLibrary', :git => 'https://please:contact@github.com/adxcorp/ADXLibrary_iOS.git', :tag => '1.5.5'
      pod 'mopub-ios-sdk', :git => 'https://please:contact@github.com/adxcorp/mopub-ios-sdk.git', :tag => '5.2.0.3'

#### - ADXLibrary Lite (v1.5.5 to be ready soon)
If you don't need Rewarded Video Ads, you can use Lite version as follows:

      pod 'ADXLibrary', :git => 'https://please:contact@github.com/adxcorp/ADXLibrary_iOS_lite.git', :tag => '1.5.3'
      pod 'mopub-ios-sdk', :git => 'https://please:contact@github.com/adxcorp/mopub-ios-sdk.git', :tag => '5.0.0.2'

###  Install git-lfs
    1) git-lfs install
    brew install git-lfs

    2) please put this command at your project folder
    git lfs install


## 2) Project Setting

### Info.plist
        <key>NSAppTransportSecurity</key>
        <dict>
                <key>NSAllowsArbitraryLoads</key>
                <true/>
        </dict>

### Build Settings
        Enable Bitcode = NO

## 3) Initialize
Before you make any ad-related calls in ```AppDelegate```, you need to go through initialization using one of Ad Unit IDs you have received from us and then call either ```showADXConsent``` or ```setConsentState```. Please note that you need to initialize and call ```showADXConsent``` only once. You may proceed to call ad-related methods after completion block gets called.

If you are not serving traffic from EU, you can simply call ```setConsentState``` to manually set GDPR consent state to ```ADXConsentStateNotRequired```. By doing so, you won't need to call ```showADXConsent``` and may proceed to call ad-related methods right away.   

For more information, please refer to [GDPR Guide](https://github.com/adxcorp/ADXLibrary_Integration/wiki/(EN)-iOS-Getting-Started#gdpr-guide).

```Objective-C
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    MPMoPubConfiguration *sdkConfig = [[MPMoPubConfiguration alloc] initWithAdUnitIdForAppInitialization:<YOUR AD UNIT ID>];
    [[MoPub sharedInstance] initializeSdkWithConfiguration:sdkConfig
                                                completion:^{
         [ADXGDPR.sharedInstance showADXConsent:^(ADXConsentState consentState, BOOL success) {
         
          }];
    }];
    return YES;
}
```
## 4) Using Rewarded Video Ads
When serving Rewarded Video Ads, you must use either MoPub or AdMob mediation but do not use both. If both mediations are used for serving Rewarded Video Ads, delegate method may not get called.

## 5) Add test device
**When serving AdMob Rewarded Video Ads, you must register your test device. Testing without registering your test device may lead to your account being banned. Follow the following instructions:**

When you run your application and load Rewarded Video using AdMob, you will see the following log:

#### - iOS
     <Google> To get test ads on this device, call:
     request.testDevices = @[ "2077ef9a63d2b398840261c8221a0c9b" ];

Copy the Device ID and register it as test device.
```Objective-C
GADRequest *request = [GADRequest request];
request.testDevices = @[ @"e527e0336ebd9354411d932aa50910ca" ];
```

# GDPR Guide

* To comply with GDPR, ```ADXGDPR``` class provides the following methods.

```Objective-C
// ADXGDPR instance return
+ (ADXGDPR *)sharedInstance;

// initializes ADXLibrary and checks whether the user is within EU and has already given GDPR consent. It then exposes GDPR consent form if necessary and updates consent state.
- (void)showADXConsent:(ADXConsentCompletionBlock)completionBlock;

// you can use the following method to manually set GDPR consent state without exposing GDPR consent form.
- (void)setConsentState:(ADXConsentState)state;

// gets user's GDPR consent state stored in ```ADXGDPR```
- (ADXConsentState)getConsentState;

// gets AD(x) Privacy Policy URL
- (NSURL *)getPrivacyPolicyURL;
```

* ```ADXConsentState``` can be one of the following four values:
```Objective-C
// user consent is unknown. Neither ```setConsentState``` or ```showADXConsent``` has been called after installation.
ADXConsentStateUnknown
// user is not within EU and GDPR consent is not required. Personalized ads will be served.
ADXConsentStateNotRequired
// user has not consented to use of personal information. Personalized ads will not be served.
ADXConsentStateDenied
// user has consented to use of personal information. Personalized ads will be served.
ADXConsentStateConfirm
```
* When running application, you need to either call ```showADXConsent``` once or use ```setConsentState``` to set consent state.
* If you are not getting traffic from EU, you can call ```setConsentState``` to manually set consent state to ```ADXConsentStateNotRequired```. By doing so, you won't need to call ```showADXConsent``` and may proceed to call ad-related methods right away. 
* Ad-related methods can be called only after ```showADXConsent```'s completion block has been called.
* You can use any one of AD Unit IDs you have received from us.


```Objective-C
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    MPMoPubConfiguration *sdkConfig = [[MPMoPubConfiguration alloc] initWithAdUnitIdForAppInitialization:<YOUR AD UNIT ID>];
    [[MoPub sharedInstance] initializeSdkWithConfiguration:sdkConfig
                                                completion:^{
         [ADXGDPR.sharedInstance showADXConsent:^(ADXConsentState consentState, BOOL success) {
         //*** call ad-related methods only after success has been called
          }];
    }];
    return YES;
}
```
* If you set ```ADXGDPR```'s ```debugState``` to ```ADXDebugLocateInEEA``` and call ```showADXConsent```, EU-only GDPR Consent Form UI will be displayed 
```Objective-C
[ADXGDPR.sharedInstance setDebugState:ADXDebugLocateInEEA];
```
* When using AdMob Rewarded Video Ads, add the extra data to ```AdRequest``` as follows:
```Objective-C
 GADRequest *request = [GADRequest request];
    
    //*** GDPR
    if ([ADXGDPR.sharedInstance getConsentState] == ADXConsentStateDenied) {
        GADExtras *extras = [[GADExtras alloc] init];
        extras.additionalParameters = @{@"npa": @"1"};
        [request registerAdNetworkExtras:extras];
    }
    request.testDevices = @[ @"e527e0336ebd9354411d932aa50910ca" ];
```
