# AdMob Rewarded Video Ad Integration

**Rewarded Video load에 시간이 걸릴 수 있으니, 미리 load 해두신 다음 사용하시는 것을 권장드립니다.**

1. App ID를 이용하여 MobileAds.initialize()로 초기화
2. RewardedVideoAdListener 추가 
3. AdRequest를 생성하여 GDPR 관련 설정이 필요할 경우 extra로 npa 데이터를 추가 (ADXConsentStateDenied 상태일 때만 npa 를 '1' 로 추가해주시면 됩니다.)
4. AD Unit ID와 함께 loadAd()로 광고 로드
5. 광고 로드가 완료되면 onRewardedVideoAdLoaded callback 호출
6. isLoaded()로 표시 할 광고가 있는지 확인 후, show()로 리워드 비디오 노출
7. 광고 시청을 모두 완료하면 onRewarded callback을 받게 되므로, onRewarded callback을 받은 경우 리워드 지급 처리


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

**Rewarded Video load에 시간이 걸릴 수 있으니, 미리 load 해두신 다음 사용하시는 것을 권장드립니다.**

1. MoPubRewardedVideoManager를 현재 activity로 초기화
2. RewardedVideoListener 추가
3. loadRewardedVideo()로 리워드 비디오 로드
4. 광고 로드가 완료되면 onRewardedVideoLoadSuccess callback 호출 
5. hasRewardedVideo()로 표시 할 광고가 있는지 확인 후, showRewardedVideo()로 리워드 비디오 노출
6. 광고 시청을 모두 완료하면 onRewardedVideoCompleted callback을 받게 되므로, onRewardedVideoCompleted callback을 받은 경우 리워드 지급 처리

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