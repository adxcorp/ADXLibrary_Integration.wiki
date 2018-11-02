# AdMob Rewarded Video Ad Integration

**Loading Rewarded Video Ads take some time. It is recommended that you pre-load it before using it.**

1. Call ```MobileAds.initialize()``` with App ID to initialize
2. Add ```RewardedVideoAdListener``` 
3. Create ```AdRequest```. If you require GDPR consent, add ```npa``` data as extra (Set ```npa``` to '1' only when state is ```ADXConsentStateDenied```)
4. Call ```loadAd``` with AD Unit ID to load ad
5. ```onRewardedVideoAdLoaded``` callback gets called when ad has been successfully loaded
6. Check if ad is available by calling ```isLoaded()``` and then call ```show()``` to show rewarded video ad
7. When rewarded video ad has finished playing, ```onRewarded``` callback gets called. Once the callback gets called, then you may proceed to reward the user. 


```JAVA
public class RewardedVideoActivity extends AppCompatActivity implements RewardedVideoAdListener {
    private RewardedVideoAd mRewardedVideoAd;
    private Button mButton;

    @Override
    protected  void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_rewarded_video);

        MobileAds.initialize(this, "<YOUR APP ID HERE>");

        mRewardedVideoAd = MobileAds.getRewardedVideoAdInstance(this);
        mRewardedVideoAd.setRewardedVideoAdListener(this);
        loadRewardedVideoDataAdMob();

        mButton = (Button)findViewById(R.id.button);
        mButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                 if (mRewardedVideoAd.isLoaded()) {
                     Log.d("eleanor", "isLoaded");
                     mRewardedVideoAd.show();
                 } else {
                     Log.d("eleanor", "isNOTLoaded");
                     loadRewardedVideoDataAdMob();
                 }
            }
        });
    }


    private void loadRewardedVideoDataAdMob() {
        Bundle extras = new Bundle();

        if (ADXGDPR.ADXConsentState.values()[ADXGDPR.getResultGDPR(this)] == ADXGDPR.ADXConsentState.ADXConsentStateDenied) {
            extras.putString("npa", "1");
        }

        AdRequest request =  new AdRequest.Builder()
                .addTestDevice("97E619D7296064A9130A9014FC1734D5")
                .addNetworkExtrasBundle(AdMobAdapter.class, extras)
                .build();

        mRewardedVideoAd.loadAd("<YOUT AD UNIT ID HERE>", request);
    }

    @Override
    public void onRewardedVideoAdLoaded() {
        Log.d("eleanor", "onRewardedVideoAdLoaded");
    }

    @Override
    public void onRewardedVideoAdOpened() {
        Log.d("eleanor", "onRewardedVideoAdOpened");
    }

    @Override
    public void onRewardedVideoStarted() {
        Log.d("eleanor", "onRewardedVideoStarted");
    }

    @Override
    public void onRewardedVideoAdClosed() {
        Log.d("eleanor", "onRewardedVideoAdClosed");
    }

    @Override
    public void onRewarded(RewardItem var1) {
        Log.d("eleanor", "onRewarded");
    }

    @Override
    public void onRewardedVideoAdLeftApplication() {
        Log.d("eleanor", "onRewardedVideoAdLeftApplication");
    }

    @Override
    public void onRewardedVideoAdFailedToLoad(int var1) {
        Log.d("eleanor", "onRewardedVideoAdFailedToLoad");
    }


```

# MoPub Rewarded Video Ad Integration

**Loading Rewarded Video Ads take some time. It is recommended that you pre-load it before using it.**

1. Initialize ```MoPubRewardedVideoManager``` with current activity
2. Add ```RewardedVideoListener```
3. Load rewarded video by calling ```loadRewardedVideo()```
4. When rewarded video is loaded, ```onRewardedVideoLoadSuccess``` callback gets called 
5. Call ```hasRewardedVideo()``` to make sure there is an ad to display then call ```showRewardedVideo()``` to show rewarded video ad
6. When rewarded video ad has finished playing, ```onRewardedVideoCompleted``` callback gets called. Once the callback gets called, then you may proceed to reward the user.

```Java
public class RewardedVideoActivity extends AppCompatActivity {
    private Button mButton;
    
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_rewarded_video);
    
        mButton = (Button) findViewById(R.id.button);
    
        MoPubRewardedVideoManager.init(this);
        MoPubRewardedVideoManager.updateActivity(this);
    
        MoPubRewardedVideos.setRewardedVideoListener(new MoPubRewardedVideoListener() {
            @Override
            public void onRewardedVideoLoadSuccess(String adUnitId) {
                // Called when the video for the given adUnitId has loaded. At this point you should be able to call MoPubRewardedVideos.showRewardedVideo(String) to show the video.
                Log.d("chiung.choi", "onRewardedVideoLoadSuccess");
                Toast.makeText(RewardedVideoActivity.this, "onRewardedVideoLoadSuccess", Toast.LENGTH_LONG).show();
            }
    
            @Override
            public void onRewardedVideoLoadFailure(String adUnitId, MoPubErrorCode errorCode) {
                // Called when a video fails to load for the given adUnitId. The provided error code will provide more insight into the reason for the failure to load.
                Log.d("chiung.choi", "onRewardedVideoLoadFailure");
                Toast.makeText(RewardedVideoActivity.this, "onRewardedVideoLoadFailure", Toast.LENGTH_LONG).show();
            }
    
            @Override
            public void onRewardedVideoStarted(String adUnitId) {
                // Called when a rewarded video starts playing.
                Log.d("chiung.choi", "onRewardedVideoStarted");
                Toast.makeText(RewardedVideoActivity.this, "onRewardedVideoStarted", Toast.LENGTH_LONG).show();
            }
    
            @Override
            public void onRewardedVideoPlaybackError(String adUnitId, MoPubErrorCode errorCode) {
                //  Called when there is an error during video playback.
                Log.d("chiung.choi", "onRewardedVideoPlaybackError");
                Toast.makeText(RewardedVideoActivity.this, "onRewardedVideoPlaybackError", Toast.LENGTH_LONG).show();
            }
    
            @Override
            public void onRewardedVideoClosed(String adUnitId) {
                // Called when a rewarded video is closed. At this point your application should resume.
                Log.d("chiung.choi", "onRewardedVideoClosed");
                Toast.makeText(RewardedVideoActivity.this, "onRewardedVideoClosed", Toast.LENGTH_LONG).show();
                loadRewardedVideo();
            }
    
            @Override
            public void onRewardedVideoCompleted(Set<String> adUnitIds, MoPubReward reward) {
                // Called when a rewarded video is completed and the user should be rewarded.
                // You can query the reward object with boolean isSuccessful(), String getLabel(), and int getAmount().
                Log.d("chiung.choi", "onRewardedVideoCompleted");
                Toast.makeText(RewardedVideoActivity.this, "onRewardedVideoCompleted", Toast.LENGTH_LONG).show();
            }
        });
    
        mButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                if (MoPubRewardedVideos.hasRewardedVideo("<YOUT AD UNIT ID HERE>")) {
                    MoPubRewardedVideos.showRewardedVideo("<YOUT AD UNIT ID HERE>");
                }
            }
        });

        loadRewardedVideo();
    }
    
    private void loadRewardedVideo() {
        MoPubRewardedVideos.loadRewardedVideo("<YOUT AD UNIT ID HERE>");
    }
    
    @Override
    public void onPause() {
        super.onPause();
        MoPub.onPause(this);
    }
    
    @Override
    public void onResume() {
        super.onResume();
        MoPub.onResume(this);
    }
    
    @Override
    public void onStart() {
        super.onStart();
        MoPub.onStart(this);
    }
    
    @Override
    public void onRestart() {
        super.onRestart();
        MoPub.onRestart(this);
    }
    
    @Override
    public void onStop() {
        super.onStop();
        MoPub.onStop(this);
    }
    
    @Override
    public void onDestroy() {
        super.onDestroy();
        MoPub.onDestroy(this);
    }
    
    @Override
    public void onBackPressed() {
        super.onBackPressed();
        MoPub.onBackPressed(this);
    }
}
```
