### Initialize, set callback

``` C#
// Use this for initialization
void Start () {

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


### Load Ad Data

#### 1) Vungle 미사용
```C#
private void RequestRewardedVideo() {
	#if UNITY_ANDROID
	string adUnitId = "<YOUR_ANDROID_ADUNIT_ID>";
	#elif UNITY_IPHONE
	string adUnitId = "<YOUR_IOS_ADUNIT_ID>";
	#else
	string adUnitId = "unexpected_platform";
	#endif

	#if UNITY_ANDROID
	extras.SetAllPlacements(new string[] { "<YOUR_VUNGLE_PLACEMENT01>", "<YOUR_VUNGLE_PLACEMENT02>" });
	#elif UNITY_IPHONE
	extras.SetAllPlacements(new string[] { "<YOUR_VUNGLE_PLACEMENT01>", "<YOUR_VUNGLE_PLACEMENT02>" });
	#endif

	// Create an empty ad request.
        AdRequest request = new AdRequest.Builder().Build();
        // Load the rewarded video ad with the request.
        this.rewardBasedVideo.LoadAd(request, adUnitId);
}
```

#### 2) Vungle 사용
```C#
private void RequestRewardedVideo() {
	#if UNITY_ANDROID
	string adUnitId = "<YOUR_ANDROID_ADUNIT_ID>";
	#elif UNITY_IPHONE
	string adUnitId = "<YOUR_IOS_ADUNIT_ID>";
	#else
	string adUnitId = "unexpected_platform";
	#endif

	#if UNITY_ANDROID
	extras.SetAllPlacements(new string[] { "<YOUR_VUNGLE_PLACEMENT01>", "<YOUR_VUNGLE_PLACEMENT02>" });
	#elif UNITY_IPHONE
	extras.SetAllPlacements(new string[] { "<YOUR_VUNGLE_PLACEMENT01>", "<YOUR_VUNGLE_PLACEMENT02>" });
	#endif

	// Create an empty ad request.
	VungleRewardedVideoMediationExtras extras = new VungleRewardedVideoMediationExtras();
	AdRequest request = new AdRequest.Builder().AddMediationExtras(extras).Build();
	this.rewardBasedVideo.LoadAd(request, adUnitId);
}
```




### Show Rewarded Video
```C#
public void GameOver() {
	if (rewardBasedVideo.IsLoaded()) {
		rewardBasedVideo.Show();
	}
}
```


### Callback function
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
