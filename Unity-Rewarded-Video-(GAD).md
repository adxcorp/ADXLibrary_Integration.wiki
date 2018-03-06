
## 1.Notice

### 1) Latest ADXGADLibrary for Unity

    Version : 1.0.0

    Release Date : 2018/03/06

### 2) GooglePlayServiceResolver
GooglePlayServiceResolver가 이미 포함되어있으시다면 저희 패키지에서 GoogleMobileAds, PlayServicesResolver를 제외하신 후 import 해주시면 됩니다.

### 3) Xcode Project
Project > General > Linked Frameworks and Libraries > libsqlite3.tbd 추가


## 2. 샘플코드

### 1) Initialize, set callback

``` C#
// Use this for initialization
void Start () {

	#if UNITY_ANDROID
	string appId = "<YOUR_ANDROID_APP_ID>";
	#elif UNITY_IPHONE
	string appId = "<YOUR_IOS_APP_ID>";
	#else
	string appId = "unexpected_platform";
	#endif

	// Initialize the Google Mobile Ads SDK.
	MobileAds.Initialize(appId);

	// Get singleton reward based video ad reference.
	this.rewardBasedVideo = RewardBasedVideoAd.Instance;

	// Called when an ad request has successfully loaded.
	rewardBasedVideo.OnAdLoaded += HandleRewardBasedVideoLoaded;
	// Called when an ad request failed to load.
	rewardBasedVideo.OnAdFailedToLoad += HandleRewardBasedVideoFailedToLoad;
	// Called when an ad is shown.
	rewardBasedVideo.OnAdOpening += HandleRewardBasedVideoOpened;
	// Called when the ad starts to play.
	rewardBasedVideo.OnAdStarted += HandleRewardBasedVideoStarted;
	// Called when the user should be rewarded for watching a video.
	rewardBasedVideo.OnAdRewarded += HandleRewardBasedVideoRewarded;
	// Called when the ad is closed.
	rewardBasedVideo.OnAdClosed += HandleRewardBasedVideoClosed;
	// Called when the ad click caused the user to leave the application.
	rewardBasedVideo.OnAdLeavingApplication += HandleRewardBasedVideoLeftApplication;

	this.RequestRewardedVideo();	
}
```


### 2) Load Ad Data

```C#
private void RequestRewardedVideo() {
	#if UNITY_ANDROID
	string adUnitId = "<YOUR_ANDROID_ADUNIT_ID>";
	#elif UNITY_IPHONE
	string adUnitId = "<YOUR_IOS_ADUNIT_ID>";
	#else
	string adUnitId = "unexpected_platform";
	#endif

	VungleRewardedVideoMediationExtras extras = new VungleRewardedVideoMediationExtras();
	#if UNITY_ANDROID
	extras.SetAllPlacements(new string[] { "<YOUR_VUNGLE_PLACEMENT01>", "<YOUR_VUNGLE_PLACEMENT02>" });
	#elif UNITY_IPHONE
	extras.SetAllPlacements(new string[] { "<YOUR_VUNGLE_PLACEMENT01>", "<YOUR_VUNGLE_PLACEMENT02>" });
	#endif

	// Create an empty ad request.
	AdRequest request = new AdRequest.Builder().AddMediationExtras(extras).Build();
	this.rewardBasedVideo.LoadAd(request, adUnitId);
}
```




### 3) Show Rewarded Video
```C#
public void GameOver() {
	if (rewardBasedVideo.IsLoaded()) {
		rewardBasedVideo.Show();
	}
}
```


### 4) Callback function
```C#
public void HandleRewardBasedVideoLoaded(object sender, EventArgs args) {
	MonoBehaviour.print("HandleRewardBasedVideoLoaded event received");
}

public void HandleRewardBasedVideoFailedToLoad(object sender, AdFailedToLoadEventArgs args) {
	MonoBehaviour.print("HandleRewardBasedVideoFailedToLoad event received with message: "+ args.Message);
}

public void HandleRewardBasedVideoOpened(object sender, EventArgs args) {
	MonoBehaviour.print("HandleRewardBasedVideoOpened event received");
}

public void HandleRewardBasedVideoStarted(object sender, EventArgs args) {
	MonoBehaviour.print("HandleRewardBasedVideoStarted event received");
}

public void HandleRewardBasedVideoClosed(object sender, EventArgs args) {
	MonoBehaviour.print("HandleRewardBasedVideoClosed event received");
}

public void HandleRewardBasedVideoRewarded(object sender, Reward args) {
	string type = args.Type;
	double amount = args.Amount;
	MonoBehaviour.print("HandleRewardBasedVideoRewarded event received for "+ amount.ToString() + " " + type);
}

public void HandleRewardBasedVideoLeftApplication(object sender, EventArgs args) {
	MonoBehaviour.print("HandleRewardBasedVideoLeftApplication event received");
}
```

## 3. 참고자료

그 외 상세한 내용을 확인하시려면 아래 AdMob 가이드 문서를 확인해주시기 바랍니다.

https://developers.google.com/admob/unity/
