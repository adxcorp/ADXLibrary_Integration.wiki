## Notice
- 혹시 GooglePlayServiceResolver가 이미 포함되어있으시다면 저희 패키지에서 GoogleMobileAds, PlayServicesResolver를 제외하신 후 import 해주시면 됩니다.

## Integration
기본적인 코드는 아래와 같습니다.

### 1) 초기화

	#if UNITY_ANDROID
	var allBannerAdUnits = new string[] { "BANNER_ADUNIT_ID" };
	var allInterstitialAdUnits = new string[] { "INTERSTITIAL_ADUNIT_ID" };
	var allRewardedVideoAdUnits = new string[] { "REWARDEDVIDEO_ADUNIT_ID" };

	MoPub.loadBannerPluginsForAdUnits(allBannerAdUnits);
	MoPub.loadInterstitialPluginsForAdUnits(allInterstitialAdUnits);
	MoPub.loadRewardedVideoPluginsForAdUnits(allRewardedVideoAdUnits);
	#elif UNITY_IPHONE
	var allBannerAdUnits = new string[] { "a9bcfae03030442da3ed277aff98713c" };
	var allInterstitialAdUnits = new string[] { "f6110c24fa8a4daf9c6159f5ea181e7d" };
	var allRewardedVideoAdUnits = new string[] { "756f6366d71f4bef88ae55c5ac13ac36" };

	MoPub.loadPluginsForAdUnits(allBannerAdUnits);
	MoPub.loadPluginsForAdUnits(allInterstitialAdUnits);
	MoPub.loadPluginsForAdUnits(allRewardedVideoAdUnits);
	#endif  


### 2) 배너 로딩
	MoPub.createBanner ("400b62ed4aba45fb9ba5161d9ca7a19f", MoPubAdPosition.BottomCenter);  

## 3) 전면 광고
### 3-1) 전면 광고 로딩
	MoPub.requestInterstitialAd ("0d771f85d6c84f2ab94d7163fdb5b58b");  
### 3-2) 전면 광고 출력
	MoPub.showInterstitialAd ("0d771f85d6c84f2ab94d7163fdb5b58b");  

## 4) 리워드 광고
### 4-1) 리워드 비디오 로딩
	MoPub.requestInterstitialAd ("0d771f85d6c84f2ab94d7163fdb5b58b");  
### 4-2) 리워드 비디오 출력
	MoPub.showRewardedVideo ("cba24206db20482db27b815b1deec598");  

## 5) 콜백 리스트
	- 첨부된 MoPubManager.cs를 통해 어떠한 콜백을 받을 수 있는지 알 수 있습니다.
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

## 6) 상세 가이드
https://www.mopub.com/resources/docs/unity-engine-integration/