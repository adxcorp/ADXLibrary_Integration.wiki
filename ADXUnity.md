# Getting started with the ADXLibrary
## Latest ADXLibrary

    Version : 1.9.2

    Release Date : 2020/11/10

전체
- https://drive.google.com/file/d/1D2hF65PTn2GsSmD3SQP9T8f6oIaoARGw/view?usp=sharing

리워드 비디오 전용
- https://drive.google.com/file/d/1VcsZvCXabfsU8mmfMfGsBhDYvRlLmRwe/view?usp=sharing

## Notice
- GooglePlayServiceResolver가 이미 포함되어있으시다면 저희 패키지에서 PlayServicesResolver를 제외하신 후 import 해주시면 됩니다.
- 1.9.0 이후 버전 연동 시, build.gradle에 compileOption이 추가되어야 합니다.
```
android {
    compileOptions {
       sourceCompatibility 1.8
       targetCompatibility 1.8
    }
}
```
- 모든 Function은 Android UI Thread에서 호출되어야 합니다.
- Android UI Thread에서 Function을 호출하는 방법은 아래와 같습니다.
```C#
AndroidJavaClass unityPlayer = new AndroidJavaClass ("com.unity3d.player.UnityPlayer");
AndroidJavaObject activity = unityPlayer.GetStatic<AndroidJavaObject> ("currentActivity");
activity.Call ("runOnUiThread", new AndroidJavaRunnable(() => {
    // Do Something
}));  
```
- Android Project로 export시에 Manifest merge fail이 발생하신다면, app_license meta-data를 ADXLibraryConfig 모듈의 AndroidManifest.xml에서 Application의 AndroidManifest.xml로 이동시켜 주시기 바랍니다.
-  Children's Online Privacy Protection Act (COPPA) 설정이 필요할 경우 아래와 같이 광고 로드시에 TagForChildDirectedTreatment를 추가해주시기 바랍니다. 
```C#
AdRequest request = new AdRequest.Builder()
        .TagForChildDirectedTreatment(true)
        .Build();

```
- iOS build run 시에 아래와 같이 MoPubSDKFramework를 로드하지 못하는 경우에는, Project > General > Embedded Binaries에 MoPubSDKFramework를 추가하여 주시기 바랍니다.
```Objective-C
dyld: Library not loaded: @rpath/MoPubSDKFramework.framework/MoPubSDKFramework
```
- **(주의) MoPub/AdMob 연동 코드를 함께 사용하시면 정상적으로 delegate method 호출이 되지 않을 수 있으므로, 반드시 하나의 연동 코드만 사용해주셔야 합니다.**

## iOS 14 대응
1.9.0 이상 SDK의 연동이 필요합니다.

아래는 iOS 14를 대응한 SDK 버전과 광고 네트워크에서 지원되는 SKAdNetwork ID 정보입니다.
| AdNetwork  | Supported AD(X) SDK | SKAdNetwork ID |
| :------------- | :-------------: | :------------- |
| AdColony   | 1.9.0 |  4PFYVQ9L8R.skadnetwork  |
| AdMob | 1.9.0 | cstr6suwn9.skadnetwork  |
| Facebook | 1.9.2 | v9wttpbfk9.skadnetwork, n38lu8286q.skadnetwork  |
| ironSource | 1.9.0 | SU67R6K2V3.skadnetwork  |
| MoPub | 1.9.1 |   |
| UnityAds | 1.9.0 | 4DZT52R2T5.skadnetwork  |
| Vungle | 1.9.1 | GTA9LK7P23.skadnetwork  |

SKAdNetwork ID 는 위의 정보 외에도 네트워크에 따라 추가 연동된 네트워크에 따라 더 많은 정보들이 존재합니다.

광고 네트워크에 지원되는 목록을 
[SKAdNetwork ID List](https://github.com/adxcorp/ADXLibrary_Integration/wiki/SKAdNetwork-ID-List) 에서 확인하여 
Info.plist 에 넣어줘야 합니다.

## (주의) Add Test Device
 **개발중 반드시 아래 내용을 참고하여 테스트 디바이스를 등록 후 사용해주시기 바랍니다. 테스트 디바이스 미등록 상태로 테스트할 경우 계정이 정지될 수 있습니다.**

ADXLibrary를 적용하여 광고를 로드하는 코드가 삽입 된 상태로 run 해주시면 아래와 같은 로그를 확인하실 수 있습니다.

#### - Android
     <Google> To get test ads on this device, call:
     request.testDevices = @[ "2077ef9a63d2b398840261c8221a0c9b" ];

#### - iOS
     I/Ads: Use AdRequest.Builder.addTestDevice("33BE2250B43518CCDA7DE426D04EE232")
     to get test ads on this device.

출력 된 Device ID를 복사하여 아래와 같이 AdRequest에서 AddTestDevice를 call 하도록 수정해주세요.

```C#
AdRequest request = new AdRequest.Builder()
    .AddTestDevice("2077ef9a63d2b398840261c8221a0c9b")
    .Build();
```

## Rewarded Video Targeting
https://developers.google.com/admob/unity/targeting
#### - COPPA
```C#
AdRequest request = new AdRequest.Builder()
        .TagForChildDirectedTreatment(true)
        .Build();
```

https://support.google.com/admob/answer/7562142
#### - Ad content filtering
```C#
AdRequest request = new AdRequest.Builder()
        .AddExtra("max_ad_content_rating", "G")
        .Build();
```


# Integration
### 1) Install git-lfs
    1) git-lfs install
    brew install git-lfs

    2) please put this command
    sudo git lfs install --system

### 2) Initialize ADXLibrary and GDPR

- 발급받으신 Ad Unit ID 중 임의의 1개를 사용하여 Initialize 함수를 호출합니다.
- OnADXConsentCompleted callback을 받은 뒤 광고 관련 함수들을 사용해주시기 바랍니다.

##### 1) 사용자의 위치 및 동의 여부를 확인하여 동의 UI 노출이 필요한 경우
##### 유럽 외 지역에서 Consent UI를 확인하시고자 할 경우에는 debugState를 1로 설정해주세요.
```C#
// debugState 0 : DEFAULT
// debugState 1 : DEBUG (InEEA)
ADXGDPRManager.InitializeWithShowADXConsent ("MOPUB AD UNIT ID or EMPTY STRING", debugState);
ADXGDPR.OnADXConsentCompleted += onADXConsentCompleted;
```
##### 2) 직접 동의 여부를 설정하시는 경우
```C#
// consentState 0 : 동의여부가 존재하지 않는 상태
// consentState 1 : 동의여부가 필요없는 지역
// consentState 2 : 사용자가 개인정보 활용 및 수집을 거부한 상태
// consentState 3 : 사용자가 개인정보 활용 및 수집을 동의한 상태
ADXGDPRManager.InitializeWithSetConsentState ("MOPUB AD UNIT ID or EMPTY STRING", consentState);
ADXGDPR.OnADXConsentCompleted += onADXConsentCompleted;
```
- 동의 여부를 확인/변경 하시는 경우 아래 함수를 사용하여 주시기 바랍니다.
```C#
// 0 : 동의여부가 존재하지 않는 상태
// 1 : 동의여부가 필요없는 지역
// 2 : 사용자가 개인정보 활용 및 수집을 거부한 상태
// 3 : 사용자가 개인정보 활용 및 수집을 동의한 상태
ADXGDPRManager.SetConsentState();
ADXGDPRManager.GetConsentState();
```
- AD(x)의 Privacy Policy 문서 URL은 아래 함수를 호출하여 사용하실수 있습니다.
```C#
ADXGDPRManager.GetPrivacyPolicyURL();
```
- Rewarded Video를 Request 하실 때에는 아래 코드를 함께 추가해주시기 바랍니다. GDPR 규정을 준수할 필요가 없는 경우 추가하지 않으셔도 됩니다.
```C#
if (ADXGDPRManager.GetConsentState () == 2) {
     AdRequest request = new AdRequest.Builder ()
                                      .AddExtra ("npa", "1")
                                      .Build ();
     ewardedVideo.LoadAd (request, admobRvAdUnitID);
}
```
### 3) Initialize AD

#### - Banner, Interstitial
```C#
#if UNITY_ANDROID

var allBannerAdUnits = new string[] { "<ANDROID_BANNER_ADUNIT_ID>" };
var allInterstitialAdUnits = new string[] { "<ANDROID_INTERSTITIAL_ADUNIT_ID>" };

MoPub.LoadBannerPluginsForAdUnits(allBannerAdUnits);
MoPub.LoadInterstitialPluginsForAdUnits(allInterstitialAdUnits);

#elif UNITY_IPHONE

var allBannerAdUnits = new string[] { "<IOS_BANNER_ADUNIT_ID>" };
var allInterstitialAdUnits = new string[] { "<IOS_INTERSTITIAL_ADUNIT_ID>" };

MoPub.LoadBannerPluginsForAdUnits(allBannerAdUnits);
MoPub.LoadInterstitialPluginsForAdUnits(allInterstitialAdUnits);

#endif  
```
#### - RewardedVideo
```C#
#if UNITY_ANDROID
string appId = "<YOUR_ANDROID_APP_ID>";
#elif UNITY_IPHONE
string appId = "<YOUR_IOS_APP_ID>";
#else
string appId = "unexpected_platform";
#endif

MobileAds.Initialize(appId);
```
# Banner
```C#
MoPub.RequestBanner ("<BANNER_ADUNIT_ID>", MoPub.AdPosition.BottomCenter, MoPub.MaxAdSize.ScreenWidthHeight50); 
```

# Interstitial
#### 1) 전면 광고 로딩
```C#
MoPub.RequestInterstitialAd ("<INTERSTITIAL_ADUNIT_ID>");  
```
#### 2) 전면 광고 출력
```C#
MoPub.ShowInterstitialAd ("<INTERSTITIAL_ADUNIT_ID>");  
```

# Rewarded Video
#### 1) 리워드 비디오 초기화
```C#
#if UNITY_ANDROID
string appId = "<YOUR_ANDROID_APP_ID>";
#elif UNITY_IPHONE
string appId = "<YOUR_IOS_APP_ID>";
#else
string appId = "unexpected_platform";
#endif

public void onADXConsentCompleted(string s) {
    MobileAds.Initialize(appId);
}
```
#### 2) 리워드 비디오 로딩
```C#
#if UNITY_ANDROID
string adUnitId = "<REWARDEDVIDEO_ADUNIT_ID>";
#elif UNITY_IPHONE
string adUnitId = "<REWARDEDVIDEO_ADUNIT_ID>";
#else
string adUnitId = "unexpected_platform";
#endif

public void LoadAdMobRV() {
    rewardedAd = new RewardedAd(adUnitId);

    rewardedAd.OnAdLoaded += HandleRewardedAdLoaded;
    rewardedAd.OnAdFailedToLoad += HandleRewardedAdFailedToLoad;
    rewardedAd.OnAdOpening += HandleRewardedAdOpening;
    rewardedAd.OnAdFailedToShow += HandleRewardedAdFailedToShow;
    rewardedAd.OnUserEarnedReward += HandleUserEarnedReward;
    rewardedAd.OnAdClosed += HandleRewardedAdClosed;

    if (ADXGDPRManager.GetConsentState() == 2) {
         // Create an empty ad request.
         AdRequest request = new AdRequest.Builder()
                                 .AddExtra("npa", "1")
                                 .Build();
         rewardedAd.LoadAd(request);
    } else {
         // Create an empty ad request.
         AdRequest request = new AdRequest.Builder()
                                 .Build();
         rewardedAd.LoadAd(request);
    }
}

```
#### 3) 리워드 비디오 재생
```C#
public showRV() {
    if (rewardedAd.IsLoaded()) {
         rewardedAd.Show();
    }
}

```

# CallBack
#### - Banner
```C#
// Fired when an ad loads in the banner. Includes the ad height.
public static event Action<string, float> OnAdLoadedEvent;

// Fired when an ad fails to load for the banner
public static event Action<string, string> OnAdFailedEvent;

// Android only. Fired when a banner ad is clicked
public static event Action<string> OnAdClickedEvent;

// Android only. Fired when a banner ad expands to encompass a greater portion of the screen
public static event Action<string> OnAdExpandedEvent;

// Android only. Fired when a banner ad collapses back to its initial size
public static event Action<string> OnAdCollapsedEvent;
```
#### - Interstitial
```C#
// Fired when an interstitial ad is loaded and ready to be shown
public static event Action<string> OnInterstitialLoadedEvent;

// Fired when an interstitial ad fails to load
public static event Action<string, string> OnInterstitialFailedEvent;

// Fired when an interstitial ad is dismissed
public static event Action<string> OnInterstitialDismissedEvent;

// iOS only. Fired when an interstitial ad expires
public static event Action<string> OnInterstitialExpiredEvent;

// Android only. Fired when an interstitial ad is displayed
public static event Action<string> OnInterstitialShownEvent;

// Android only. Fired when an interstitial ad is clicked
public static event Action<string> OnInterstitialClickedEvent;
```
#### - Rewarded Video
```C#
// Ad event fired when the reward video ad has been received.
event EventHandler<EventArgs> OnAdLoaded;

// Ad event fired when the reward video ad has failed to load.
event EventHandler<AdFailedToLoadEventArgs> OnAdFailedToLoad;

// Ad event fired when the reward video ad is opened.
event EventHandler<EventArgs> OnAdOpening;

// Ad event fired when the reward video ad has failed to show.
event EventHandler<AdFailedToLoadEventArgs> OnAdFailedToShow;

// Ad event fired when the reward video ad has rewarded the user.
event EventHandler<Reward> OnUserEarnedReward;

// Ad event fired when the reward video ad is closed.
event EventHandler<EventArgs> OnAdClosed;
```

> #### 상세 가이드
> Banner : https://developers.mopub.com/publishers/unity/banner
>
> Interstitial : https://developers.mopub.com/publishers/unity/interstitial
>
> Rewarded Video : https://developers.google.com/admob/unity/rewarded-ads


# MoPub Rewarded Video

#### 1) 리워드 비디오 초기화
```C#
#if UNITY_ANDROID
var allRewardedAdUnits = new string[] { "<YOUR_ANDROID_AD_UNIT_ID>" };
MoPub.LoadRewardedVideoPluginsForAdUnits(allRewardedAdUnits);
#elif UNITY_IPHONE
var allRewardedAdUnits = new string[] { "<YOUR_IOS_AD_UNIT_ID>" };
MoPub.LoadRewardedVideoPluginsForAdUnits(allRewardedAdUnits);
#endif
```

#### 2) 리워드 비디오 로드
```C#
#if UNITY_ANDROID
MoPub.RequestRewardedVideo ("<YOUR_ANDROID_AD_UNIT_ID>"); 
#elif UNITY_IPHONE
MoPub.RequestRewardedVideo ("<YOUR_IOS_AD_UNIT_ID>"); 
#endif
```

#### 2) 리워드 비디오 재생
```C#
#if UNITY_ANDROID
MoPub.ShowRewardedVideo ("<YOUR_ANDROID_AD_UNIT_ID>"); 
#elif UNITY_IPHONE
MoPub.ShowRewardedVideo ("<YOUR_IOS_AD_UNIT_ID>"); 
#endif
```

#### 3) callback
```C#
// Fired when a rewarded video finishes loading and is ready to be displayed
public static event Action<string> OnRewardedVideoLoadedEvent;

// Fired when a rewarded video fails to load. Includes the error message.
public static event Action<string, string> OnRewardedVideoFailedEvent;

// iOS only. Fired when a rewarded video expires
public static event Action<string> OnRewardedVideoExpiredEvent;

// Fired when an rewarded video is displayed
public static event Action<string> OnRewardedVideoShownEvent;

// Fired when an rewarded video is clicked
public static event Action<string> OnRewardedVideoClickedEvent;

// Fired when a rewarded video fails to play. Includes the error message.
public static event Action<string, string> OnRewardedVideoFailedToPlayEvent;

// Fired when a rewarded video completes. Includes all the data available about the reward.
public static event Action<string, string, float> OnRewardedVideoReceivedRewardEvent;

// Fired when a rewarded video closes
public static event Action<string> OnRewardedVideoClosedEvent;

// iOS only. Fired when a rewarded video event causes another application to open
public static event Action<string> OnRewardedVideoLeavingApplicationEvent;
```