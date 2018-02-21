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


# Integration


### 0) Latest ADXLibrary

    Version : 1.2.1

    Release Date : 2018/02/07

### 1) AndroidManifest.xml 수정
- PlugIns/Android/ADXLibraryConfig/AndroidManifest.xml의 app_license value에 제공받은 app license를 입력합니다.
- com.adxcorp.adsample을 현재 사용하는 패키지명으로 수정합니다.

### 2) 초기화
```C#
#if UNITY_ANDROID
var allBannerAdUnits = new string[] { "BANNER_ADUNIT_ID" };
var allInterstitialAdUnits = new string[] { "INTERSTITIAL_ADUNIT_ID" };
var allRewardedVideoAdUnits = new string[] { "REWARDEDVIDEO_ADUNIT_ID" };

MoPub.loadBannerPluginsForAdUnits(allBannerAdUnits);
MoPub.loadInterstitialPluginsForAdUnits(allInterstitialAdUnits);
MoPub.loadRewardedVideoPluginsForAdUnits(allRewardedVideoAdUnits);
#elif UNITY_IPHONE
var allBannerAdUnits = new string[] { "BANNER_ADUNIT_ID" };
var allInterstitialAdUnits = new string[] { "INTERSTITIAL_ADUNIT_ID" };
var allRewardedVideoAdUnits = new string[] { "REWARDEDVIDEO_ADUNIT_ID" };

MoPub.loadPluginsForAdUnits(allBannerAdUnits);
MoPub.loadPluginsForAdUnits(allInterstitialAdUnits);
MoPub.loadPluginsForAdUnits(allRewardedVideoAdUnits);
#endif  
```

# Banner
```C#
MoPub.createBanner ("BANNER_ADUNIT_ID", MoPubAdPosition.BottomCenter);  
```

# Interstitial
#### 1) 전면 광고 로딩
```C#
MoPub.requestInterstitialAd ("INTERSTITIAL_ADUNIT_ID");  
```
#### 2) 전면 광고 출력
```C#
MoPub.showInterstitialAd ("INTERSTITIAL_ADUNIT_ID");  
```

# Rewarded Video
#### 1) 리워드 비디오 초기화
```C#
MoPub.initializeRewardedVideo();
```
#### 2) 리워드 비디오 로딩
```C#
MoPub.requestRewardedVideo ("REWARDEDVIDEO_ADUNIT_ID");  
```
#### 3) 리워드 비디오 출력
```C#
MoPub.showRewardedVideo ("REWARDEDVIDEO_ADUNIT_ID");  
```

# CallBack
첨부된 MoPubManager.cs를 통해 어떠한 콜백을 받을 수 있는지 알 수 있습니다.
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
	
// Fired when a rewarded video finishes loading and is ready to be displayed
public static event Action<string> onRewardedVideoLoadedEvent;
	
// Fired when a rewarded video fails to load. Includes the error message.
public static event Action<string> onRewardedVideoFailedEvent;
	
// iOS only. Fired when a rewarded video expires
public static event Action<string> onRewardedVideoExpiredEvent;
	
// Fired when an rewarded video is displayed
public static event Action<string> onRewardedVideoShownEvent;
	
// Fired when an rewarded video is clicked
public static event Action<string> onRewardedVideoClickedEvent;
	
// Fired when a rewarded video fails to play. Includes the error message.
public static event Action<string> onRewardedVideoFailedToPlayEvent;
	
// Fired when a rewarded video completes. Includes all the data available about the reward.
public static event Action<RewardedVideoData> onRewardedVideoReceivedRewardEvent;
	
// Fired when a rewarded video closes
public static event Action<string> onRewardedVideoClosedEvent;
	
// iOS only. Fired when a rewarded video event causes another application to open
public static event Action<string> onRewardedVideoLeavingApplicationEvent;  
```


> #### 상세 가이드
>
> https://www.mopub.com/resources/docs/unity-engine-integration/



