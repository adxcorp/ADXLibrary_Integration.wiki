# AdMob Rewarded Video Ad Integration

**Rewarded Video load에 시간이 걸릴 수 있으니, 미리 load 해두신 다음 사용하시는 것을 권장드립니다.**

1. App ID를 이용하여 MobileAds.initialize()로 메인 액티비티에서 초기화
2. AdRequest를 생성하여 GDPR 관련 설정이 필요할 경우 extra로 npa 데이터를 추가 (ADXConsentStateDenied 상태일 때만 npa 를 '1' 로 추가해주시면 됩니다.)
3. AD Unit ID와 함께 loadAd()로 광고 로드
5. 광고 로드가 완료되면 onAdLoaded callback 호출
6. RewardedAd 객체의 null 체크를 통해 표시할 광고가 있는지 확인 후, show()로 리워드 비디오 노출
7. 광고 시청을 모두 완료하면 onUserEarnedReward callback을 받게 되므로, onUserEarnedReward callback을 받은 경우 리워드 지급 처리


```JAVA
public class RewardedVideoAdMobActivity extends AppCompatActivity {

    private RewardedAd mRewardedAd;

    private final String adUnitID = "<YOUT AD UNIT ID HERE>";

    public void loadAd() {
        Bundle extras = new Bundle();

        if (ADXGDPR.ADXConsentState.values()[ADXGDPR.getResultGDPR(this)] == ADXGDPR.ADXConsentState.ADXConsentStateDenied) {
            extras.putString("npa", "1");
        }
        AdRequest adRequest = new AdRequest.Builder()
                .addNetworkExtrasBundle(AdMobAdapter.class, extras)
                .build();

        RewardedAd.load(this, adUnitID, adRequest, new RewardedAdLoadCallback() {
            @Override
            public void onAdLoaded(@NonNull RewardedAd rewardedAd) {
	            // Ad successfully loaded.
	            
                mRewardedAd = rewardedAd;

                mRewardedAd.setFullScreenContentCallback(new FullScreenContentCallback() {
                    @Override
                    public void onAdFailedToShowFullScreenContent(@NonNull AdError adError) {
	                    // Ad failed to display.
                    }

                    @Override
                    public void onAdShowedFullScreenContent() {
	                    // Ad opened.
                        mRewardedAd = null;
                    }

                    @Override
                    public void onAdDismissedFullScreenContent() {
	                    // Ad closed.
                        loadAd();
                    }

                    @Override
                    public void onAdImpression() {
                    }
                });
            }

            @Override
            public void onAdFailedToLoad(@NonNull LoadAdError loadAdError) {
	            // Ad failed to load.
            }
        });
    }

    public void showAd() {

        if (mRewardedAd != null) {
            mRewardedAd.show(this, new OnUserEarnedRewardListener() {
                @Override
                public void onUserEarnedReward(@NonNull RewardItem rewardItem) {
                    // User earned reward.
                }
            });
        } else {
            Log.d(TAG, "The rewarded ad wasn't loaded yet.");
            loadAd();
        }
    }

    @Override
    protected void onDestroy() {
        mRewardedAd = null;

        super.onDestroy();
    }
}
```

# MoPub Rewarded Video Ad Integration

**Rewarded Video load에 시간이 걸릴 수 있으니, 미리 load 해두신 다음 사용하시는 것을 권장드립니다.**

1. MoPubRewardedAdManager를 현재 activity로 초기화
2. RewardedAdListener 추가
3. loadRewardedVideo()로 리워드 비디오 로드
4. 광고 로드가 완료되면 onRewardedAdLoadSuccess callback 호출 
5. hasRewardedAd()로 표시 할 광고가 있는지 확인 후, showRewardedAd()로 리워드 비디오 노출
6. 광고 시청을 모두 완료하면 onRewardedAdCompleted callback을 받게 되므로, onRewardedAdCompleted callback을 받은 경우 리워드 지급 처리

```Java
public class RewardedVideoActivity extends AppCompatActivity {

    private Button mButton;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_rewarded_video);

        MoPubRewardedAdManager.init(this);
        MoPubRewardedAdManager.updateActivity(this);

        loadRewardedVideoDataMoPub();

        mButton = (Button) findViewById(R.id.button);
        mButton.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {

                if (MoPubRewardedAds.hasRewardedAd(DefineAdUnitId.REWARDED_VIDEO_AD_UNIT_ID)) {
                    Log.d(TAG, "isLoaded");
                    MoPubRewardedAds.showRewardedAd(DefineAdUnitId.REWARDED_VIDEO_AD_UNIT_ID);
                } else {
                    Log.d(TAG, "isNOTLoaded");
                    loadRewardedVideoDataMoPub();
                }
            }
        });

        MoPubRewardedAds.setRewardedAdListener(new MoPubRewardedAdListener() {
            @Override
            public void onRewardedAdLoadSuccess(String adUnitId) {
                // Called when the ad for the given adUnitId has loaded. At this point you should be able to call MoPubRewardedAds.showRewardedAd() to show the ad.
            }

            @Override
            public void onRewardedAdLoadFailure(String adUnitId, MoPubErrorCode moPubErrorCode) {
                // Called when the ad fails to load for the given adUnitId. The provided error code will provide more insight into the reason for the failure to load.
            }

            @Override
            public void onRewardedAdStarted(String adUnitId) {
                // Called when a rewarded ad starts playing.
            }

            @Override
            public void onRewardedAdShowError(String adUnitId, MoPubErrorCode moPubErrorCode) {
                //  Called when there is an error while attempting to show the ad.
            }

            @Override
            public void onRewardedAdClicked(String adUnitId) {
                //  Called when a rewarded ad is clicked.
            }

            @Override
            public void onRewardedAdClosed(String adUnitId) {
                // Called when a rewarded ad is closed. At this point your application should resume.
            }

            @Override
            public void onRewardedAdCompleted(Set<String> set, MoPubReward moPubReward) {
                // Called when a rewarded ad is completed and the user should be rewarded.
                // You can query the reward object with boolean isSuccessful(), String getLabel(), and int getAmount().
            }
        });
    }

    private void loadRewardedVideoDataMoPub() {
        MoPubRewardedAds.loadRewardedAd(DefineAdUnitId.REWARDED_VIDEO_AD_UNIT_ID);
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