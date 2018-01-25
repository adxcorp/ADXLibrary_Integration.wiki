# Getting started with the ADXLibrary

### 1) build.gradle
```Java
    android {
        defaultConfig {
            manifestPlaceholders = [app_license: "Key발급필요,연락요망"]
        }
    }
    repositories {
        // ... other project repositories
        jcenter()
        maven { url 'https://jitpack.io' }
        maven { url 'https://maven.google.com' }
    }

    // ...

    dependencies {
        // 라이브러리 전체를 포함할 경우(추가 시 god@adxcorp.kr로 노티 필요)
        compile 'com.github.adxcorp.ADXLibrary_Android:adx-library:1.10.2'

        // 네이티브만 포함할 경우
        compile 'com.github.adxcorp.ADXLibrary_Android:adx-library-native:1.10.2'

        // 전면/배너만 포함할 경우
        compile 'com.github.adxcorp.ADXLibrary_Android:adx-library-standard:1.10.2'
        // 한국 네트워크가 포함된 전면/배너 패키지(추가 시 god@adxcorp.kr로 노티 필요)
        compile 'com.github.adxcorp.ADXLibrary_Android:adx-library-standard-korea:1.10.2'

        // 리워드 비디오만 포함할 경우
        compile 'com.github.adxcorp.ADXLibrary_Android:adx-library-rewarded-video:1.10.2'

        // 예를 들어 전면/배너/네이티브를 포함할 경우 아래와 같이 추가하시면 됩니다.
        compile 'com.github.adxcorp.ADXLibrary_Android:adx-library-standard:1.10.2'
        compile 'com.github.adxcorp.ADXLibrary_Android:adx-library-native:1.10.2'

        // Google Play Service Ads 10.2.4 버전을 사용합니다.
        compile 'com.google.android.gms:play-services-ads:10.2.4'
        // Facebook Audience Network SDK 4.25.0 버전을 사용합니다.
        compile 'com.facebook.android:audience-network-sdk:4.25.0'
    }
```
# Banner Integration
### 1) XML 레이아웃에 아래와 같이 MoPubView를 선언합니다.
```Java
    <com.mopub.mobileads.MoPubView
        android:id="@+id/adview"
        android:layout_width="fill_parent"
        android:layout_height="50dp"
    />
```
### 2) 배너를 로드하고, 종료 시 배너를 Destroy하도록 처리해줍니다.
```Java
    public class BannerActivity extends AppCompatActivity {
        private MoPubView mMoPubView;
    
        @Override
        protected void onCreate(@Nullable Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_banner);
    
            mMoPubView = (MoPubView) findViewById(R.id.adview);
            mMoPubView.setAdUnitId(DefineAdUnitId.BANNER_AD_UNIT_ID);
            mMoPubView.setBannerAdListener(new MoPubView.BannerAdListener() {
                @Override
                public void onBannerLoaded(MoPubView banner) {
    
                }
    
                @Override
                public void onBannerFailed(MoPubView banner, MoPubErrorCode errorCode) {
    
                }
    
                @Override
                public void onBannerClicked(MoPubView banner) {
    
                }
    
                @Override
                public void onBannerExpanded(MoPubView banner) {
    
                }
    
                @Override
                public void onBannerCollapsed(MoPubView banner) {
    
                }
            });
            mMoPubView.loadAd();
        }
    
        @Override
        protected void onDestroy() {
            super.onDestroy();
    
            mMoPubView.destroy();
        }
    }
```

# Interstitial Integration
### 1) 전면광고를 생성하고 보여주는 샘플 코드입니다.
MoPubInterstitial을 생성한 후 Listener를 설정하고 load 후, 로드가 완료되었을 때 보여줄 수 있습니다.
```Java
    public class InterstitialActivity extends AppCompatActivity {
        private MoPubInterstitial mMoPubInterstitial;
    
        @Override
        protected void onCreate(@Nullable Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
    
            mMoPubInterstitial = new MoPubInterstitial(this, DefineAdUnitId.INTERSTITIAL_AD_UNIT_ID);
            mMoPubInterstitial.setInterstitialAdListener(new MoPubInterstitial.InterstitialAdListener() {
                @Override
                public void onInterstitialLoaded(MoPubInterstitial interstitial) {
                    // If you want to show when loaded interstitial, you should remove comment below a line.
                    // mMoPubInterstitial.show();
                }
    
                @Override
                public void onInterstitialFailed(MoPubInterstitial interstitial, MoPubErrorCode errorCode) {
                }
    
                @Override
                public void onInterstitialShown(MoPubInterstitial interstitial) {
    
                }
    
                @Override
                public void onInterstitialClicked(MoPubInterstitial interstitial) {
    
                }
    
                @Override
                public void onInterstitialDismissed(MoPubInterstitial interstitial) {
    
                }
            });
    
            mMoPubInterstitial.load();
        }
    
        @Override
        protected void onDestroy() {
            super.onDestroy();
    
            mMoPubInterstitial.destroy();
        }
    }
```

# Native Ad Integration (한개의 View를 가져와 사용하는 경우)
### Application
```Java
    @Override
    public void onCreate() {
        super.onCreate();

        NativeAdFactory.init(this);

        // for Native Ad
        NativeAdFactory.setViewBinder(DefineAdUnitId.NATIVE_AD_UNIT_ID, new ViewBinder.Builder(R.layout.layout_native_ad)
                .mainImageId(R.id.mainImageId)
                .iconImageId(R.id.iconImageId)
                .titleId(R.id.titleId)
                .callToActionId(R.id.callToActionId)
                .privacyInformationIconImageId(R.id.privacyInformationIconImageId)
                .build());
        NativeAdFactory.preloadAd(DefineAdUnitId.NATIVE_AD_UNIT_ID);
    }
```
### Activity (or Fragment)
```Java
        private View mAdView;
        private NativeAd mNativeAd;
    
        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_native_ad_factory);
    
            NativeAdFactory.addListener(mListener);
            NativeAdFactory.loadAd(DefineAdUnitId.NATIVE_AD_UNIT_ID);
        }
    
        @Override
        protected void onDestroy() {
            NativeAdFactory.removeListener(mListener);
    
            if(mNativeAd != null) {
                mNativeAd.destroy();
                mNativeAd = null;
            }
    
            super.onDestroy();
        }
    
        private NativeAdFactory.NativeAdListener mListener = new NativeAdFactory.NativeAdListener() {
            @Override
            public void onSuccess(String s, NativeAd nativeAd) {
                if(DefineAdUnitId.NATIVE_AD_UNIT_ID.equals(s)) {
                    mNativeAd = nativeAd;
                    mAdView = NativeAdFactory.getNativeAdView(NativeAdFactoryActivity.this, DefineAdUnitId.NATIVE_AD_UNIT_ID, mContentView, null);
                    mContentView.addView(mAdView);
                }
            }
    
            @Override
            public void onFailure(String s) {
            }
        };
```
# Native Ad Integration (RecyclerView를 이용하는 경우)
### Application
```Java
    @Override
    public void onCreate() {
        super.onCreate();

        NativeAdFactory.init(this);

        // for Native Ad
        NativeAdFactory.setViewBinder(DefineAdUnitId.NATIVE_AD_UNIT_ID, new ViewBinder.Builder(R.layout.layout_native_ad)
                .mainImageId(R.id.mainImageId)
                .iconImageId(R.id.iconImageId)
                .titleId(R.id.titleId)
                .callToActionId(R.id.callToActionId)
                .privacyInformationIconImageId(R.id.privacyInformationIconImageId)
                .build());
    }
```
### Activity (or Fragment)
```Java
    private MoPubRecyclerAdapter mRecyclerAdapter;
    private RecyclerView mRecyclerView;

    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_native_ad_recyclerview);

        mRecyclerView = (RecyclerView) findViewById(R.id.native_recycler_view);

        final RecyclerView.Adapter originalAdapter = new DemoRecyclerAdapter();

        mRecyclerAdapter = NativeAdFactory.getMoPubRecyclerAdapter(this, originalAdapter, DefineAdUnitId.NATIVE_AD_UNIT_ID);

        mRecyclerView.setAdapter(mRecyclerAdapter);
        mRecyclerView.setLayoutManager(new LinearLayoutManager(this));
        mRecyclerAdapter.loadAds(DefineAdUnitId.NATIVE_AD_UNIT_ID);
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();
        mRecyclerAdapter.destroy();
    }
```
# Rewarded Video Ad Integration
### 리워드 비디오의 주요 호출 흐름은 
1) MoPubRewardedVideos.loadRewardedVideo를 호출하여 미리 비디오 광고를 preload해놓은 후 
2) MoPubRewardedVideos.showRewardedVideo로 광고를 표시합니다. 
3) 사용자가 광고를 모두 시청 완료한 경우 onRewardedVideoCompleted 콜백이 올라오게 되므로 해당 콜백 내에서 리워드 지급 처리를 해주시면 됩니다.

### Activity
```Java
    public class RewardedVideoActivity extends AppCompatActivity {
        private Button mButton;
    
        @Override
        protected void onCreate(Bundle savedInstanceState) {
            super.onCreate(savedInstanceState);
            setContentView(R.layout.activity_rewarded_video);
    
            mButton = (Button) findViewById(R.id.button);
    
            MoPubRewardedVideos.initializeRewardedVideo(this);
            MoPub.onCreate(this);
    
            loadRewardedVideo();
    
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
                    if (MoPubRewardedVideos.hasRewardedVideo("cba24206db20482db27b815b1deec598")) {
                        MoPubRewardedVideos.showRewardedVideo("cba24206db20482db27b815b1deec598");
                    }
                }
            });
        }
    
        private void loadRewardedVideo() {
            MoPubRewardedVideos.loadRewardedVideo("cba24206db20482db27b815b1deec598");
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
