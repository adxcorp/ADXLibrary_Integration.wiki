# AdMob Rewarded Video Ad Integration

**Rewarded Video load에 시간이 걸릴 수 있으니, 미리 load 해두신 다음 사용하시는 것을 권장드립니다.**

1. App ID를 이용하여 MobileAds.initialize()로 메인 액티비티에서 초기화
2. AdRequest를 생성하여 GDPR 관련 설정이 필요할 경우 extra로 npa 데이터를 추가 (ADXConsentStateDenied 상태일 때만 npa 를 '1' 로 추가해주시면 됩니다.)
3. AD Unit ID와 함께 loadAd()로 광고 로드
5. 광고 로드가 완료되면 onRewardedAdLoaded callback 호출
6. isLoaded()로 표시 할 광고가 있는지 확인 후, show()로 리워드 비디오 노출
7. 광고 시청을 모두 완료하면 onUserEarnedReward callback을 받게 되므로, onUserEarnedReward callback을 받은 경우 리워드 지급 처리


```JAVA
public class RewardedVideoActivity extends AppCompatActivity implements RewardedVideoAdListener {
    private RewardedVideoAd mRewardedVideoAd;
    private Button mButton;

    @Override
    protected  void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_rewarded_video);

        MobileAds.initialize(this, "<YOUR APP ID HERE>");

        mButton = (Button) findViewById(R.id.buttonAdMob);
        mButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                showAd();
            }
        });

        loadAd();
    }
    
    public void loadAd() {
        rewardedAd = createAndLoadRewardedAd();
    }

    public RewardedAd createAndLoadRewardedAd() {

        RewardedAd rewardedAd = new RewardedAd(this, "<YOUT AD UNIT ID HERE>");

        RewardedAdLoadCallback adLoadCallback = new RewardedAdLoadCallback() {
            @Override
            public void onRewardedAdLoaded() {
                // Ad successfully loaded.
                Log.d(TAG, "onRewardedAdLoaded");
                Toast.makeText(RewardedVideoAdMobActivity.this, "onRewardedVideoAdLoaded", Toast.LENGTH_LONG).show();
            }

            @Override
            public void onRewardedAdFailedToLoad(int errorCode) {
                // Ad failed to load.
                Log.d(TAG, "onRewardedAdFailedToLoad : " + errorCode);
                Toast.makeText(RewardedVideoAdMobActivity.this, "onRewardedAdFailedToLoad : " + errorCode, Toast.LENGTH_LONG).show();

            }
        };

        Bundle extras = new Bundle();

        if (ADXGDPR.ADXConsentState.values()[ADXGDPR.getResultGDPR(this)] == ADXGDPR.ADXConsentState.ADXConsentStateDenied) {
            extras.putString("npa", "1");
        }

        AdRequest request = new AdRequest.Builder()
                .addNetworkExtrasBundle(AdMobAdapter.class, extras)
                .build();
        request.isTestDevice(this);

        rewardedAd.loadAd(request, adLoadCallback);
        return rewardedAd;
    }

    public void showAd() {
        if (rewardedAd != null && rewardedAd.isLoaded()) {
            RewardedAdCallback adCallback = new RewardedAdCallback() {
                @Override
                public void onRewardedAdOpened() {
                    // Ad opened.
                    Log.d(TAG, "onRewardedAdOpened");
                }

                @Override
                public void onRewardedAdClosed() {
                    // Ad closed.
                    Log.d(TAG, "onRewardedAdClosed");

                    loadAd();
                }

                @Override
                public void onUserEarnedReward(@NonNull RewardItem reward) {
                    // User earned reward.
                    Log.d(TAG, "onUserEarnedReward");
                }

                @Override
                public void onRewardedAdFailedToShow(int errorCode) {
                    // Ad failed to display.
                    Log.d(TAG, "onRewardedAdFailedToShow : " + errorCode);
                }
            };

            rewardedAd.show(this, adCallback);
        } else {
            Log.d(TAG, "The rewarded ad wasn't loaded yet.");

            loadAd();
        }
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