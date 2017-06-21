# Getting started with the ADXLibrary

## 1) build.gradle
    repositories {
        // ... other project repositories
        jcenter()
        maven { url 'https://jitpack.io' }
    }

    // ...

    dependencies {
    // ... other project dependencies
        compile 'com.github.adxcorp:AdxLibrary_NativeOnly:1.7.8'
    }
## 2) Application
    @Override
    public void onCreate() {
        super.onCreate();

        AdxLibrary.init(this);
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
