# Getting started with the ADXLibrary

## 1) build.gradle
    android {
        defaultConfig {
            manifestPlaceholders = [app_license: ""]
        }
    }

    repositories {
        // ... other project repositories
        jcenter()
        maven { url 'https://jitpack.io' }
    }

    // ...

    dependencies {
        // ... other project dependencies
        // You can choose our pacakge for your needs, if you want to use native ad only, you can choose native only package
        // Full package
        compile 'com.github.adxcorp:AdxLibrary:1.9.12'
        // Or Only Native ad package
        compile 'com.github.adxcorp:AdxLibrary_NativeOnly:1.9.12'
    }

# Banner Integration
## 1) Define a slot for your banner ad in your layout XML
    <com.mopub.mobileads.MoPubView
        android:id="@+id/adview"
        android:layout_width="fill_parent"
        android:layout_height="50dp"
    />

## 2) Load an ad into the banner slot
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


# Interstitial Integration
## 1) Create and display an interstitial ad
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


# Native Ad Integration (for retrive View)
## Application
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

## Activity (or Fragment)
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

# Native Ad Integration (for using RecyclerView Adapter)
## Application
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

## Activity (or Fragment)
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