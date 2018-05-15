# Notice
- 혹시 GooglePlayServiceResolver가 이미 포함되어있으시다면 저희 패키지에서 GoogleMobileAds, PlayServicesResolver를 제외하신 후 import 해주시면 됩니다.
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
- **개발중 가급적이면 아래 항목을 참고하여 테스트 디바이스를 등록 후 사용해주시기 바랍니다.**
# Add test device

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
# Rewarded Video Targeting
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


### 0) Latest ADXLibrary

    Version : 1.0.6

    Release Date : 2018/04/25

### 1) AndroidManifestTemplate.xml 수정
- PlugIns/Android/ADXLibraryConfig/AndroidManifestTemplate.xml의 app_license value에 제공받은 app license를 입력합니다.
- ADXUnityPackage를 import 하신 경우에는 ${applicationId}을 현재 사용하는 패키지명으로 수정합니다.

### 2) 초기화
#### - Banner, Interstitial
```C#
#if UNITY_ANDROID
var allBannerAdUnits = new string[] { "<BANNER_ADUNIT_ID>" };
var allInterstitialAdUnits = new string[] { "<INTERSTITIAL_ADUNIT_ID>" };

MoPub.loadBannerPluginsForAdUnits(allBannerAdUnits);
MoPub.loadInterstitialPluginsForAdUnits(allInterstitialAdUnits);
#elif UNITY_IPHONE

var allBannerAdUnits = new string[] { "<BANNER_ADUNIT_ID>" };
var allInterstitialAdUnits = new string[] { "<INTERSTITIAL_ADUNIT_ID>" };

MoPub.loadPluginsForAdUnits(allBannerAdUnits);
MoPub.loadPluginsForAdUnits(allInterstitialAdUnits);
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
MoPub.createBanner ("<BANNER_ADUNIT_ID>", MoPubAdPosition.BottomCenter);  
```

# Interstitial
#### 1) 전면 광고 로딩
```C#
MoPub.requestInterstitialAd ("<INTERSTITIAL_ADUNIT_ID>");  
```
#### 2) 전면 광고 출력
```C#
MoPub.showInterstitialAd ("<INTERSTITIAL_ADUNIT_ID>");  
```

# Rewarded Video
#### 1) 리워드 비디오 초기화
```C#
this.rewardBasedVideo = RewardBasedVideoAd.Instance;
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

VungleRewardedVideoMediationExtras extras = new VungleRewardedVideoMediationExtras();

#if UNITY_ANDROID
extras.SetAllPlacements(new string[] { "<VUNGLE_PLACEMENT_REFERENCE_ID>"});
#elif UNITY_IPHONE
extras.SetAllPlacements(new string[] { "<VUNGLE_PLACEMENT_REFERENCE_ID>" });
#endif

AdRequest request = new AdRequest.Builder().AddMediationExtras(extras).Build();
this.rewardBasedVideo.LoadAd(request, adUnitId);
```
#### 3) 리워드 비디오 출력
```C#
if (rewardBasedVideo.IsLoaded()) {
	rewardBasedVideo.Show();
}
```

# CallBack
#### - Banner
```C#
// Fired when an ad loads in the banner. Includes the ad height.
public static event Action<float> onAdLoadedEvent;
	
// Fired when an ad fails to load for the banner
public static event Action<string> onAdFailedEvent;

// Android only. Fired when a banner ad is clicked
public static event Action<string> onAdClickedEvent;
	
// Android only. Fired when a banner ad expands to encompass a greater portion of the screen
public static event Action<string> onAdExpandedEvent;
	
// Android only. Fired when a banner ad collapses back to its initial size
public static event Action<string> onAdCollapsedEvent;
```
#### - Interstitial
```C#
// Fired when an interstitial ad is loaded and ready to be shown
public static event Action<string> onInterstitialLoadedEvent;
	
// Fired when an interstitial ad fails to load
public static event Action<string> onInterstitialFailedEvent;
	
// Fired when an interstitial ad is dismissed
public static event Action<string> onInterstitialDismissedEvent;
	
// iOS only. Fired when an interstitial ad expires
public static event Action<string> onInterstitialExpiredEvent;
	
// Android only. Fired when an interstitial ad is displayed
public static event Action<string> onInterstitialShownEvent;
	
// Android only. Fired when an interstitial ad is clicked
public static event Action<string> onInterstitialClickedEvent;
```
#### - Rewarded Video
```C#
// Ad event fired when the reward based video ad has been received.
event EventHandler<EventArgs> OnAdLoaded;

// Ad event fired when the reward based video ad has failed to load.
event EventHandler<AdFailedToLoadEventArgs> OnAdFailedToLoad;

// Ad event fired when the reward based video ad is opened.
event EventHandler<EventArgs> OnAdOpening;

// Ad event fired when the reward based video ad has started playing.
event EventHandler<EventArgs> OnAdStarted;

// Ad event fired when the reward based video ad has rewarded the user.
event EventHandler<Reward> OnAdRewarded;

// Ad event fired when the reward based video ad is closed.
event EventHandler<EventArgs> OnAdClosed;

// Ad event fired when the reward based video ad is leaving the application.
event EventHandler<EventArgs> OnAdLeavingApplication;
```	



> #### 상세 가이드
> Banner, Interstitial : https://www.mopub.com/resources/docs/unity-engine-integration/
>
> Rewarded Video : https://developers.google.com/admob/unity/rewarded-video



