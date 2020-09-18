
# Getting started with ADXLibrary
가입을 원하시면 join@adxcorp.kr로 연락 부탁 드립니다.

## 0) Latest ADXLibrary

    Version : 1.8.0

    Release Date : 2020/09/18

## 1) Using Cocoapods

### Podfile
#### - ADXLibrary
      source 'https://github.com/adxcorp/AdxLibrary_iOS_Release.git'
      source 'https://github.com/CocoaPods/Specs.git'      

      # 배너, 네이티브, 전면
      pod 'ADXLibrary', '1.8.0'
      pod 'ADXLibrary-FBAudienceNetwork', '1.8.0'

      # 리워드 비디오 사용 시 추가
      pod 'ADXLibrary-Vungle', '1.8.0'
      pod 'ADXLibrary-UnityAds', '1.8.0'
      pod 'ADXLibrary-AdColony', '1.8.0'

## 2) Project Setting

### Info.plist
        <key>NSAppTransportSecurity</key>
        <dict>
                <key>NSAllowsArbitraryLoads</key>
                <true/>
        </dict>

        <key>GADApplicationIdentifier</key>
        <string>YOUR APP ID</string>

### Build Settings
        Enable Bitcode = NO

## 3) iOS 14 대응
1.8.0 이상 SDK의 연동이 필요합니다.

아래는 iOS 14를 대응한 SDK 버전과 광고 네트워크에서 지원되는 SKAdNetwork ID 정보입니다.
| AdNetwork  | Supported AD(X) SDK | SKAdNetwork ID |
| :------------- | :-------------: | :------------- |
| AdColony   | 1.8.0 |  4PFYVQ9L8R.skadnetwork  |
| AdMob | 1.8.0 | cstr6suwn9.skadnetwork  |
| Facebook | - |   |
| ironSource | 1.8.0 | SU67R6K2V3.skadnetwork  |
| MoPub | - |   |
| UnityAds | 1.8.0 | 4DZT52R2T5.skadnetwork  |
| Vungle | - |   |

SKAdNetwork ID 는 위의 정보 외에도 네트워크에 따라 추가 연동된 네트워크에 따라 더 많은 정보들이 존재합니다.

광고 네트워크에 지원되는 목록을 
[SKAdNetwork ID List](https://github.com/adxcorp/ADXLibrary_Integration/wiki/SKAdNetwork-ID-List) 에서 확인하여 
Info.plist 에 넣어줘야 합니다.

## 4) Initialize

AppDelegate에서 광고 관련 코드를 호출하기 전, 발급받으신 Ad Unit ID 중 하나만 사용하여 initialize 해주시고, showADXConsent 또는 setConsentState를 호출해주시면 됩니다. completion block이 호출된 후 광고 관련 코드를 사용해주시고, initialize 및 showADXConsent는 한 번만 호출해주시면 됩니다.

EU 트래픽이 없으신 경우에는 setConsentState를 이용하여 ADXConsentStateNotRequired로 동의 여부를 업데이트 해주시고 showADXConsent 호출 없이 바로 사용하시면 됩니다.

상세한 내용은 하단의 [GDPR 가이드](https://github.com/adxcorp/ADXLibrary_Integration/wiki/iOS-Getting-Started#gdpr-guide)를 참고하여 주시면 됩니다.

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
## 5) Rewarded Video 연동 선택
MoPub/AdMob 연동 코드를 함께 사용하시면 정상적으로 delegate method 호출이 되지 않을 수 있으므로, 반드시 하나의 연동 코드만 사용해주셔야 합니다.

## 6) Add test device
AdMob Rewarded Video를 이용하실 경우 개발중 반드시 아래 내용을 참고하여 테스트 디바이스를 등록 후 사용해주시기 바랍니다. 테스트 디바이스 미등록 상태로 테스트할 경우 계정이 정지될 수 있습니다.

AdMob을 이용하여 Rewarded Video를 로드하는 코드가 삽입 된 상태로 run 해주시면 아래와 같은 로그를 확인하실 수 있습니다.

#### - iOS
     <Google> To get test ads on this device, call:
     request.testDevices = @[ "2077ef9a63d2b398840261c8221a0c9b" ];

이 device ID를 복사하여 테스트 디바이스로 등록해주시면 됩니다. 
```Objective-C
GADRequest *request = [GADRequest request];
request.testDevices = @[ @"e527e0336ebd9354411d932aa50910ca" ];
```

## 7) 디버깅 로그 활성화
미디에이션이 정상 동작 확인을 위해 Initialize 하기 전에 아래와 같이 추가해야 합니다.
```Objective-C
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    [ADXGDPR.sharedInstance setLogEnable:YES];
    return YES;
}
```

# GDPR Guide

* GDPR 규정을 준수하기 위해 ADXGDPR class 에서 제공하고 있는 아래와 같은 function을 사용하실수 있습니다.

```Objective-C
// ADXGDPR instance return
+ (ADXGDPR *)sharedInstance;

// GDPR 규정을 준수하기 위하여 기존 동의 여부, EU 사용자 여부를 확인하여 개인정보 수집 및 이용에 대한 동의 화면을 노출하여 동의 정보를 저장합니다.
- (void)showADXConsent:(ADXConsentCompletionBlock)completionBlock;

// ADX에서 제공하는 동의 화면을 사용하지 않으실 경우, 아래 function을 이용하여 직접 동의 여부를 설정하실수 있습니다.
- (void)setConsentState:(ADXConsentState)state;

// ADXGDPR에 설정된 사용자의 동의 정보를 확인하실 수 있습니다.
- (ADXConsentState)getConsentState;

// ADX의 Privacy Policy URL을 요청할 수 있습니다.
- (NSURL *)getPrivacyPolicyURL;
```

* ADXConsentState는 아래와 같은 4가지 상태가 존재합니다.
```Objective-C
// 아직 동의 정보가 존재하지 않는 사용자로 설치 후 setConsentState나 showADXConsent가 호출되지 않은 상태입니다. 개인화 광고가 노출되지 않습니다.
ADXConsentStateUnknown
// EU내의 사용자가 아니므로 동의여부가 불필요한 사용자입니다. 개인화 광고가 노출됩니다.
ADXConsentStateNotRequired
// 개인정보 활용 동의 화면에서 거절을 선택한 사용자입니다. 개인화 광고가 노출되지 않습니다.
ADXConsentStateDenied
// 개인정보 활용 동의 화면에서 승인을 선택한 사용자입니다. 개인화 광고가 노출됩니다.
ADXConsentStateConfirm
```
* Application 실행시 AppDelegate에서 1회 showADXConsent를 호출하여 주시거나, setConsentState를 이용하여 동의 정보를 전달하여 주시면 됩니다.
* EU 트래픽이 없으신 경우에는 setConsentState를 이용하여 ADXConsentStateNotRequired로 동의 여부를 업데이트 해주시고 showADXConsent 호출 없이 바로 사용하셔도 됩니다.
* 광고 관련 코드는 showADXConsent의 completion block이 호출된 후 사용하여 주세요.
* AD Unit ID는 발급받으신 것들 중 임의의 것을 하나 사용해주시면 됩니다.


```Objective-C
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    MPMoPubConfiguration *sdkConfig = [[MPMoPubConfiguration alloc] initWithAdUnitIdForAppInitialization:<YOUR AD UNIT ID>];
    [[MoPub sharedInstance] initializeSdkWithConfiguration:sdkConfig
                                                completion:^{
         [ADXGDPR.sharedInstance showADXConsent:^(ADXConsentState consentState, BOOL success) {
         //*** success가 호출 된 후 광고 관련 코드를 사용해주시기 바랍니다.
          }];
    }];
    return YES;
}
```
* ADXGDPR의 debugState를 ADXDebugLocateInEEA로 설정하고 showADXConsent를 호출해주시면 EU 내에서 노출되는 Consent UI를 확인하실수 있습니다.
```Objective-C
[ADXGDPR.sharedInstance setDebugState:ADXDebugLocateInEEA];
```
* AdMob Rewarded Video를 사용하실 경우 AdRequest에 다음과 같이 extra data를 추가해주시면 됩니다.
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