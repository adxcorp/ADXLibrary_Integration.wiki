# Native Ad Integration 
Native Ad의 경우, 광고에 사용 될 layout을 직접 구성하시고 다음 코드와 같이 사용 방식에 따라 구분하여 구현해주시면 됩니다.

## 1) layout 구성

Native 광고의 필수 구성 요소로는 Icon Image, Title Text, CTA Button, Sponsored(AD) Tag, Privacy Icon 이 있습니다. 이 요소들은 반드시 포함하여 구성하여 주시고, 광고 컨텐츠를 덮는 레이어가 없어야 합니다. 또한 텍스트 변경, 이미지 변경, 터치시 액션 변경 등 광고 컨텐츠에 관련된 부분을 가공하거나 변경하지 않도록 주의 부탁드립니다.

아래 샘플 소스의 layout_media_native_ad.xml, layout_native_ad.xml을 참조하실 수 있습니다.
https://github.com/adxcorp/ADXLibrary_Sample_Android

## 2) 하나의 View로 사용하실 경우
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
                  .build());
          NativeAdFactory.setAdxViewBinder(DefineAdUnitId.NATIVE_AD_UNIT_ID, new ADXViewBinder.Builder(R.layout.layout_media_native_ad)
                .mediaViewContainerId(R.id.mediaContainerId)
                .adIconViewContainerId(R.id.adIconContainerId)
                .titleId(R.id.titleId)
                .adChoiceContainerId(R.id.adChoicesContainerId)
                .callToActionId(R.id.callToActionId)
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
## 3) RecyclerView를 이용하는 경우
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
                  .build());
          NativeAdFactory.setAdxViewBinder(DefineAdUnitId.NATIVE_AD_UNIT_ID, new ADXViewBinder.Builder(R.layout.layout_media_native_ad)
                .mediaViewContainerId(R.id.mediaContainerId)
                .adIconViewContainerId(R.id.adIconContainerId)
                .titleId(R.id.titleId)
                .adChoiceContainerId(R.id.adChoicesContainerId)
                .callToActionId(R.id.callToActionId)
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

# Close Ad Integration

Close Ad 용으로 발급드린 Unit ID를 사용하여 아래와 같이 구현해주시면 됩니다.

```Java
import com.adxcorp.nativead.CloseAdFactory;

public class AppWallActivity extends AppCompatActivity {
    @Override
    protected void onCreate(@Nullable Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_app_wall);
        ButterKnife.bind(this);


        CloseAdFactory.init(this, UNIT_ID, "Exit Message");
        CloseAdFactory.preloadAd();
    }

    @Override
    public void onBackPressed() {
        CloseAdFactory.showCloseAd(this, new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialogInterface, int i) {
                Log.d("chiung.choi", "onClick positive button");

                finish();
            }
        }, new DialogInterface.OnClickListener() {
            @Override
            public void onClick(DialogInterface dialogInterface, int i) {
                Log.d("chiung.choi", "onCancel");
            }
        });
    }

    @Override
    protected void onDestroy() {
        CloseAdFactory.destroy();

        super.onDestroy();
    }
```

