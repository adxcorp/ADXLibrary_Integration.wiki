# Getting started with the ADXLibrary

이전 버전의 가이드가 필요하신 경우 아래 링크에서 확인해주시기 바랍니다.

> [이전 버전 가이드로 이동](https://github.com/adxcorp/ADXLibrary_Integration/wiki/Android/ec256df207061c62843ca62c0cb6696141435d3f)

### Latest ADXLibrary

    Version : 1.12.12

    Release Date : 2018/10/29

### Upgrade guide from 1.11.x to 1.12.x
MainActivity onCreate에서 광고 관련 코드를 호출하기 전, 아래와 같이 추가해주시면 됩니다. onResult가 호출 된 다음 광고 관련 코드를 작성해주세요.

#### 1) 사용자의 위치 및 동의 여부를 확인하여 동의 UI 노출이 필요한 경우
```JAVA
ADXGDPR.initWithShowAdxConsent(activity, "<YOUR AD Unit ID>", isDebug, new ADXGDPR.ADXConsentListener() {
        @Override
        public void onResult(ADXGDPR.ADXConsentState adxConsentState) {
                
        }
});
```
#### 2) 직접 동의 여부를 설정하시는 경우
```JAVA
ADXGDPR.initWithSaveGDPRState(activity, "<YOUR AD Unit ID>", adxConsentState, new ADXGDPR.ADXConsentListener() {
        @Override
        public void onResult(ADXGDPR.ADXConsentState adxConsentState) {

        }
});
```

#### (주의) Native Ad와 관련된 function을 initialize function과 동일한 activity에서 호출하시는 경우
initWithShowAdxConsent 또는 initWithSaveGDPRState와 같은 initialize function을 호출하시기 전, NativeAdFactory.init()과 NativeAdFactory.setViewBinder()를 먼저 호출해주시고, 아래 예시 코드와 같이 ADXConsentListener의 onResult 내에서 NativeAdFactory.preloadAd()를 호출해주셔야 합니다.

```JAVA
NativeAdFactory.init(context);
NativeAdFactory.setViewBinder(DefineAdUnitId.NATIVE_AD_UNIT_ID, new ViewBinder.Builder(R.layout.layout_native_ad)
                .mainImageId(R.id.mainImageId)
                .iconImageId(R.id.iconImageId)
                .titleId(R.id.titleId)
                .privacyInformationIconImageId(R.id.privacyInformationIconImageId)
                .callToActionId(R.id.callToActionId)
                .addExtra("ad_choices_container", R.id.ad_choices_container)
                .build());

ADXGDPR.initWithShowAdxConsent(this, DefineAdUnitId.BANNER_AD_UNIT_ID, true, new ADXGDPR.ADXConsentListener() {
        @Override
        public void onResult(ADXGDPR.ADXConsentState adxConsentState) {
                NativeAdFactory.preloadAd(DefineAdUnitId.NATIVE_AD_UNIT_ID);
        }

});
```



### 0) (주의) compileSdkVersion

> #### compileSdkVersion이 27 이상인 경우 반드시 Google Play Service Ads 15.0.1 버전을 사용해주시기 바랍니다.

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
    compile 'com.github.adxcorp.ADXLibrary_Android:adx-library:1.12.12'

    // 네이티브만 포함할 경우
    compile 'com.github.adxcorp.ADXLibrary_Android:adx-library-native:1.12.12'

    // 전면/배너만 포함할 경우
    compile 'com.github.adxcorp.ADXLibrary_Android:adx-library-standard:1.12.12'
    // 한국 네트워크가 포함된 전면/배너 패키지(추가 시 god@adxcorp.kr로 노티 필요)
    compile 'com.github.adxcorp.ADXLibrary_Android:adx-library-standard-korea:1.12.12'

    // 리워드 비디오만 포함할 경우
    compile 'com.github.adxcorp.ADXLibrary_Android:adx-library-rewarded-video:1.12.12'

    // 예를 들어 전면/배너/네이티브를 포함할 경우 아래와 같이 추가하시면 됩니다.
    compile 'com.github.adxcorp.ADXLibrary_Android:adx-library-standard:1.12.12'
    compile 'com.github.adxcorp.ADXLibrary_Android:adx-library-native:1.12.12'

    // Google Play Service Ads 12.0.1 버전을 사용합니다.
    compile 'com.google.android.gms:play-services-ads:12.0.1'
    // Facebook Audience Network SDK 4.28.2 버전을 사용합니다.
    compile 'com.facebook.android:audience-network-sdk:4.28.2'
}
```
### 2) (주의) Rewarded Video 연동 선택
MoPub/AdMob 연동 코드를 함께 사용하시면 정상적으로 callback 호출이 되지 않을 수 있으므로, 반드시 하나의 연동 코드만 사용해주셔야 합니다.

### 3) (주의) Add test device
**AdMob을 이용하실 경우 개발중 반드시 아래 내용을 참고하여 테스트 디바이스를 등록 후 사용해주시기 바랍니다. 테스트 디바이스 미등록 상태로 테스트할 경우 계정이 정지될 수 있습니다.**

AdMob을 이용하여 Rewarded Video를 로드하는 코드가 삽입 된 상태로 run 해주시면 아래와 같은 로그를 확인하실 수 있습니다.

#### - Android
     <Google> To get test ads on this device, call:
     request.testDevices = @[ "2077ef9a63d2b398840261c8221a0c9b" ];


출력 된 Device ID를 복사하여 아래와 같이 AdRequest에서 AddTestDevice를 call 하도록 수정해주세요.

```JAVA
AdRequest request = new AdRequest.Builder()
    .addTestDevice("2077ef9a63d2b398840261c8221a0c9b")
    .build();
```

### GDPR Guide

* GDPR 규정을 준수하기 위해 ADXGDPR class 에서 제공하고 있는 아래와 같은 function을 사용하실수 있습니다.

```JAVA
// ADXLibrary의 GDPR 클래스를 초기화 하고, GDPR 규정을 준수하기 위하여 기존 동의 여부와 EU 사용자 여부를 확인하여 개인정보 수집 및 이용에 대한 동의 화면을 노출하여 동의 정보를 저장합니다.
public static void initWithShowAdxConsent(final Activity activity, String mopubAdUnitId, final boolean isDebug, final ADXConsentListener gdprListener)

// ADXLibrary의 GDPR 클래스를 초기화 하고, 동의 화면 노출 없이 직접 동의 여부를 설정합니다.
public static void initWithSaveGDPRState(final Context context, final String mopubAdUnitId, final ADXConsentState consentState, final ADXConsentListener gdprListener)

// ADXGDPR에 설정된 사용자의 동의 정보를 확인하실 수 있습니다.
public static int getResultGDPR(Context context)

// 직접 동의 여부를 설정합니다.
public static void saveResultGDPR(Context context, ADXGDPR.ADXConsentState consentState)

// ADX의 Privacy Policy URL을 요청할 수 있습니다.
public static String getPrivacyURL()

```

* ADXConsentState는 아래와 같은 4가지 상태가 존재합니다.
```JAVA
// 동의여부가 존재하지 않는 사용자로, initialize function 미호출 상태입니다. 개인화 광고가 노출되지 않습니다.
ADXConsentStateUnknown
// EU내의 사용자가 아니므로 동의여부가 불필요한 사용자입니다. 개인화 광고가 노출됩니다.
ADXConsentStateNotRequired
// 개인정보 활용 동의 화면에서 거절을 선택한 사용자입니다. 개인화 광고가 노출되지 않습니다.
ADXConsentStateDenied
// 개인정보 활용 동의 화면에서 승인을 선택한 사용자입니다. 개인화 광고가 노출됩니다.
ADXConsentStateConfirm
```
* Application 실행시 원하시는 방식에 맞춰 initWithShowAdxConsent 또는 initWithSaveGDPRState를 호출해주시면 됩니다.
* EU 트래픽이 없으신 경우에는 initWithSaveGDPRState를 이용하여 ADXConsentStateNotRequired로 동의 여부를 업데이트 해주시면 됩니다.
* initWithShowAdxConsent의 isDebug를 true로 설정하시면 EU 내에서 노출되는 Consent UI를 확인하실수 있습니다.
* 광고 관련 코드는 ADXConsentListener의 onResult가 호출된 후 사용하여 주세요.
* NativeAdFactory의 init()과
setViewBinder()가 initialize function과 동일한 avticity에서 호출될 경우, initialize function 보다 먼저 호출해주세요.
* initialize function의 AD Unit ID는 발급받으신 것들 중 임의의 것을 하나 사용해주시면 됩니다.
* AdMob Rewarded Video를 사용하실 경우 AdRequest에 다음과 같이 extra data를 추가해주시면 됩니다.
```JAVA
Bundle extras = new VungleExtrasBuilder(placements).build();

if (ADXGDPR.ADXConsentState.values()[ADXGDPR.getResultGDPR(this)] == ADXGDPR.ADXConsentState.ADXConsentStateDenied) {
        extras.putString("npa", "1");
}

AdRequest request =  new AdRequest.Builder()
        .addTestDevice("97E619D7296064A9130A9014FC1734D5")
        .addNetworkExtrasBundle(VungleAdapter.class, extras)
        .build();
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
### 전면광고를 생성하고 보여주는 샘플 코드입니다.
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
# AppWall Integration
```Java
import com.mopub.nativeads.AppWallFactory;

public class AppWallActivity extends AppCompatActivity {
    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_app_wall);
        ButterKnife.bind(this);

        AppWallFactory.init(this, APP_ID, UNIT_ID);
        AppWallFactory.preloadAppWall();
    }


    @OnClick(R.id.btn_app_wall)
    public void onAppWall() {
        AppWallFactory.showAppWall(this);
    }
```
# Native Ad Integration (한개의 View를 가져와 사용하는 경우)
### MainActivity
```Java
@Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

          NativeAdFactory.init(this);

          // for Native Ad
          NativeAdFactory.setViewBinder(DefineAdUnitId.NATIVE_AD_UNIT_ID, new ViewBinder.Builder(R.layout.layout_native_ad)
                  .mainImageId(R.id.mainImageId)
                  .iconImageId(R.id.iconImageId)
                  .titleId(R.id.titleId)
                  .callToActionId(R.id.callToActionId)
                  .privacyInformationIconImageId(R.id.privacyInformationIconImageId)
                  .addExtra("ad_choices_container", R.id.ad_choices_container)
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
}
```
# Native Ad Integration (RecyclerView를 이용하는 경우)
### MainActivity
```Java
@Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

          NativeAdFactory.init(this);

          // for Native Ad
          NativeAdFactory.setViewBinder(DefineAdUnitId.NATIVE_AD_UNIT_ID, new ViewBinder.Builder(R.layout.layout_native_ad)
                  .mainImageId(R.id.mainImageId)
                  .iconImageId(R.id.iconImageId)
                  .titleId(R.id.titleId)
                  .callToActionId(R.id.callToActionId)
                  .privacyInformationIconImageId(R.id.privacyInformationIconImageId)
                  .addExtra("ad_choices_container", R.id.ad_choices_container)
                  .build());
          NativeAdFactory.preloadAd(DefineAdUnitId.NATIVE_AD_UNIT_ID);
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
# MoPub Rewarded Video Ad Integration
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
    
        MoPubRewardedVideoManager.init(this);
        MoPubRewardedVideoManager.updateActivity(this);
    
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
# AdMob Rewarded Video Ad Integration
1) App ID를 이용하여 MobileAds.initialize()로 초기화
2) MobileAds.getRewardedVideoAdInstance()로 RewardedVideoAd instence를 받아오시고
3) AdRequest를 생성하여 GDPR 관련 설정이 필요할 경우 extra로 npa 데이터를 추가하고, AD Unit ID와 함께 loadAd()로 광고를 로드합니다.
4) 사용자가 광고를 모두 시청 완료한 경우 onRewarded 콜백이 올라오게 되므로 해당 콜백 내에서 리워드 지급 처리를 해주시면 됩니다.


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