


# Getting started with the ADXLibrary
가입을 원하시면 join@adxcorp.kr로 연락 부탁 드립니다.

## 0) Latest ADXLibrary

    Version : 1.5.5

    Release Date : 2018/09/11

## 1) Using Cocoapods

### Podfile
#### - ADXLibrary
      pod 'ADXLibrary', :git => 'https://please:contact@github.com/adxcorp/ADXLibrary_iOS.git', :tag => '1.5.5'
      pod 'mopub-ios-sdk', :git => 'https://please:contact@github.com/adxcorp/mopub-ios-sdk.git', :tag => '5.2.0.3'

#### - ADXLibrary Lite (1.5.5 지원 준비중)
Rewarded Video를 사용하지 않으시는 경우 좀 더 가벼운 Lite 버전을 아래와 같이 사용하실수 있습니다.

      pod 'ADXLibrary', :git => 'https://please:contact@github.com/adxcorp/ADXLibrary_iOS_lite.git', :tag => '1.5.3'
      pod 'mopub-ios-sdk', :git => 'https://please:contact@github.com/adxcorp/mopub-ios-sdk.git', :tag => '5.0.0.2'

###  Install git-lfs
    1) git-lfs install
    brew install git-lfs

    2) please put this command at your project folder
    git lfs install


## 2) Project Setting

### Info.plist
        <key>NSAppTransportSecurity</key>
        <dict>
                <key>NSAllowsArbitraryLoads</key>
                <true/>
        </dict>

### Build Settings
        Enable Bitcode = NO

## 3) Initialize

AppDelegate에서 광고 관련 코드를 호출하기 전, 아래와 같이 코드를 추가해주시면 됩니다. 발급받으신 Ad Unit ID 중 하나만 사용하여 initialize 해주시고, completion이 호출 된 다음 광고 관련 코드를 작성해주세요. initialize function은 한 번만 호출해주시면 됩니다.

EU 트래픽이 없으신 경우에는 initWithSaveGDPRState를 이용하여 ADXConsentStateNotRequired로 동의 여부를 업데이트 해주시면 되며, initWithShowAdxConsent의 isDebug를 true로 설정하시면 EU 내에서 노출되는 Consent UI를 확인하실수 있습니다.

상세한 내용은 하단의 GDPR 가이드를 참고하여 주시면 됩니다.

```Objective-C
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    MPMoPubConfiguration *sdkConfig = [[MPMoPubConfiguration alloc] initWithAdUnitIdForAppInitialization:<YOUR AD UNIT ID>];
    [[MoPub sharedInstance] initializeSdkWithConfiguration:sdkConfig
                                                completion:^{
         [ADXGDPR.sharedInstance showADXConsent:^(ADXConsentState consentState, BOOL success) {
         
          }];
    }];
    return YES;
}
```
## 4) Rewarded Video 연동 선택
MoPub/AdMob 연동 코드를 함께 사용하시면 정상적으로 delegate method 호출이 되지 않을 수 있으므로, 반드시 하나의 연동 코드만 사용해주셔야 합니다.

## 5) Add test device
AdMob Rewarded Video를 이용하실 경우 개발중 반드시 아래 내용을 참고하여 테스트 디바이스를 등록 후 사용해주시기 바랍니다. 테스트 디바이스 미등록 상태로 테스트할 경우 계정이 정지될 수 있습니다.

AdMob을 이용하여 Rewarded Video를 로드하는 코드가 삽입 된 상태로 run 해주시면 아래와 같은 로그를 확인하실 수 있습니다.

#### - iOS
     <Google> To get test ads on this device, call:
     request.testDevices = @[ "2077ef9a63d2b398840261c8221a0c9b" ];

이 device ID를 복사하여 테스트 디바이스로 등록해주시면 됩니다. 
```Objective-C
GADRequest *request = [GADRequest request];
request.testDevices = @[ @"e527e0336ebd9354411d932aa50910ca" ];
```

# GDPR Guide

* GDPR 규정을 준수하기 위해 ADXGDPR class 에서 제공하고 있는 아래와 같은 function을 사용하실수 있습니다.

```Objective-C
// ADXGDPR instance return
+ (ADXGDPR *)sharedInstance;

// GDPR 규정을 준수하기 위하여 기존 동의 여부, EU 사용자 여부를 확인하여 개인정보 수집 및 이용에 대한 동의 화면을 노출하여 동의 정보를 저장합니다.
- (void)showADXConsent:(ADXConsentCompletionBlock)completionBlock;

// ADX에서 제공하는 동의 화면을 사용하지 않으실 경우, 아래 function을 이용하여 직접 동의 여부를 설정하실수 있습니다.
- (void)setConsentState:(ADXConsentState)state;

// ADXGDPR에 설정된 사용자의 동의 정보를 확인하실 수 있습니다.
- (ADXConsentState)getConsentState;

// ADX의 Privacy Policy URL을 요청할 수 있습니다.
- (NSURL *)getPrivacyPolicyURL;
```

* ADXConsentState는 아래와 같은 4가지 상태가 존재합니다.
```Objective-C
// 아직 동의 정보가 존재하지 않는 사용자로 설치 후 아직 setConsentState나 showADXConsent가 호출되지 않은 상태입니다. 개인화 광고가 노출되지 않습니다.
ADXConsentStateUnknown
// EU내의 사용자가 아니므로 동의여부가 불필요한 사용자입니다. 개인화 광고가 노출됩니다.
ADXConsentStateNotRequired
// 개인정보 활용 동의 화면에서 거절을 선택한 사용자입니다. 개인화 광고가 노출되지 않습니다.
ADXConsentStateDenied
// 개인정보 활용 동의 화면에서 승인을 선택한 사용자입니다. 개인화 광고가 노출됩니다.
ADXConsentStateConfirm
```
* Application 실행시 AppDelegate에서 1회 showADXConsent를 호출하여 주시거나, setConsentState를 이용하여 동의 정보를 전달하여 주시면 됩니다.
* EU 트래픽이 없으신 경우에는 setConsentState를 이용하여 ADXConsentStateNotRequired로 동의 여부를 업데이트 해주시고 showADXConsent 호출 없이 바로 사용하셔도 됩니다.
* 광고 관련 코드는 showADXConsent의 completion block이 호출된 후 사용하여 주세요.
* AD Unit ID는 발급받으신 것들 중 임의의 것을 하나 사용해주시면 됩니다.


```Objective-C
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    MPMoPubConfiguration *sdkConfig = [[MPMoPubConfiguration alloc] initWithAdUnitIdForAppInitialization:<YOUR AD UNIT ID>];
    [[MoPub sharedInstance] initializeSdkWithConfiguration:sdkConfig
                                                completion:^{
         [ADXGDPR.sharedInstance showADXConsent:^(ADXConsentState consentState, BOOL success) {
         //*** success가 호출 된 후 광고 관련 코드를 사용해주시기 바랍니다.
          }];
    }];
    return YES;
}
```
* ADXGDPR의 debugState를 ADXDebugLocateInEEA로 설정하고 showADXConsent를 호출해주시면 EU 내에서 노출되는 Consent UI를 확인하실수 있습니다.
```Objective-C
[ADXGDPR.sharedInstance setDebugState:ADXDebugLocateInEEA];
```
* AdMob Rewarded Video를 사용하실 경우 AdRequest에 다음과 같이 extra data를 추가해주시면 됩니다.
```Objective-C
 GADRequest *request = [GADRequest request];
    
    //*** GDPR
    if ([ADXGDPR.sharedInstance getConsentState] == ADXConsentStateDenied) {
        GADExtras *extras = [[GADExtras alloc] init];
        extras.additionalParameters = @{@"npa": @"1"};
        [request registerAdNetworkExtras:extras];
    }
    request.testDevices = @[ @"e527e0336ebd9354411d932aa50910ca" ];
```

# Banner Integration
## MyViewController.h
```Objective-C
#import "MPAdView.h"

@interface MyViewController : UIViewController <MPAdViewDelegate>

@property (nonatomic) MPAdView *adView;

@end
```
## MyViewController.m
```Objective-C
#import "MyViewController.h"

@implementation MyViewController

- (void)viewDidLoad {
    // ... your other -viewDidLoad code ...

    self.adView = [[MPAdView alloc] initWithAdUnitId:@"<YOUR_ADUNIT_ID_HERE>"
                                                     size:MOPUB_BANNER_SIZE];
    self.adView.delegate = self;
    self.adView.frame = CGRectMake((self.view.bounds.size.width - MOPUB_BANNER_SIZE.width) / 2, 
                                  self.view.bounds.size.height - MOPUB_BANNER_SIZE.height,
                                  MOPUB_BANNER_SIZE.width, MOPUB_BANNER_SIZE.height);
    [self.view addSubview:self.adView];
    [self.adView loadAd];
    [super viewDidLoad];
}

#pragma mark - <MPAdViewDelegate>
- (UIViewController *)viewControllerForPresentingModalView {
    return self;
}
...
@end
```
## Receiving Additional Delegate Callbacks
MPAdViewDelegate에는 광고가 성공적으로 로드 되었을 때나 modal view가 present 되거나 dismiss 될 때 등, 여러가지 이벤트 callback이 존재합니다. MPAdview.h의 MPAdViewDelegate protocol을 확인해보시면 이러한 callback method의 리스트를 확인하실 수 있습니다. 필요에 따라 사용해주세요.

## Handling rotation
rotation 지원이 필요하시다면 orientation이 변경될 때에 adView의 ```rotateToOrientation:``` 함수를 호출해주세요. 몇몇 케이스에서는 (e.g. iAd) 회전할때 광고 컨텐츠의 사이즈가 변경될 수 있습니다. 이러한 케이스를 위하여 orientation이 변경된 후 사이즈와 포지션을 다시 잡아주세요.

```Objective-C
- (void)willRotateToInterfaceOrientation:(UIInterfaceOrientation)toInterfaceOrientation
                                duration:(NSTimeInterval)duration {
    [self.adView rotateToOrientation:toInterfaceOrientation];
}

- (void)didRotateFromInterfaceOrientation:(UIInterfaceOrientation)fromInterfaceOrientation {
    CGSize size = [self.adView adContentViewSize];
    CGFloat centeredX = (self.view.bounds.size.width - size.width) / 2;
    CGFloat bottomAlignedY = self.view.bounds.size.height - size.height;
    self.adView.frame = CGRectMake(centeredX, bottomAlignedY, size.width, size.height);
}
```
# Interstitial Integration
## MyViewController.h
```Objective-C
#import "MPInterstitialAdController.h"

@interface MyViewController : UIViewController <MPInterstitialAdControllerDelegate>

@property (nonatomic, retain) MPInterstitialAdController *interstitial;

@end
```
## MyViewController.m
```Objective-C
#import "MyViewController.h"

@implementation MyViewController

// Our loadView implementation will pre-fetch our interstitial ad.
- (void)loadView {
    // ... your other -loadView code ...
    [self loadInterstitial];
}

- (void)loadInterstitial {
    // Instantiate the interstitial using the class convenience method.
    self.interstitial = [MPInterstitialAdController
    interstitialAdControllerForAdUnitId:@"<YOUR_ADUNIT_ID_HERE>"];

    // Fetch the interstitial ad.
    [self.interstitial loadAd];
}

// Present the ad only after it is ready.
- (void)levelDidEnd {
    if (self.interstitial.ready) [self.interstitial showFromViewController:self];
    else {
        // The interstitial wasn't ready, so continue as usual.
    }
}
```
## Receiving optional delegate callbacks

MPInterstitialAdControllerDelegate에는 광고가 성공적으로 로드 되었을 때나 present 되거나 dismiss 될 때 등, 여러가지 이벤트 callback이 존재합니다. MPInterstitialAdController.h의 MPInterstitialAdControllerDelegate protocol을 확인해보시면 이러한 callback method의 리스트를 확인하실 수 있습니다. 필요에 따라 사용해주세요.

#  AppWall Integration
### AppWall Initialize and Preload
```Objective-C
- (void)viewDidLoad {
    [super viewDidLoad];
    
    [AppWallFactory init:@"<YOUR_APP_ID>" adUnitId:@"<YOUR_ADUNIT_ID>"];
    [AppWallFactory preloadAppWall];
}
```
### AppWall Show
```Objective-C
- (IBAction)selectShowAd:(id)sender {
    [AppWallFactory showAppWall:self];
}
```

# Native Ad Integration (for retrive View)

## Define the Layout of Your Ad
### YourNativeAdView.h
```Objective-C
@interface YourNativeAdView : UIView <MPNativeAdRendering>
        
@property (strong, nonatomic) UILabel *titleLabel;
@property (strong, nonatomic) UILabel *mainTextLabel;
@property (strong, nonatomic) UILabel *callToActionLabel;
@property (strong, nonatomic) UIImageView *iconImageView;
@property (strong, nonatomic) UIImageView *mainImageView;
@property (strong, nonatomic) UIImageView *privacyInformationIconImageView;
        
@end
```
### YoutNativeAdView.m
```Objective-C
@implementation YourNativeAdView
...
        
- (void)layoutSubviews
{
    [super layoutSubviews];
    // layout your views
}

- (UILabel *)nativeMainTextLabel
{
    return self.mainTextLabel;
}

- (UILabel *)nativeTitleTextLabel
{
    return self.titleLabel;
}

- (UILabel *)nativeCallToActionTextLabel
{
    return self.callToActionLabel;
}

- (UIImageView *)nativeIconImageView
{
    return self.iconImageView;
}

- (UIImageView *)nativeMainImageView
{
    return self.mainImageView;
}

- (UIImageView *)nativePrivacyInformationIconImageView
{
    return self.privacyInformationIconImageView;
}   

@end
```
### MyViewController.m
```Objective-C

- (void)viewDidLoad {
     [super viewDidLoad];
     // register renderingViewClass
     [[NativeAdFactory sharedInstance] setRenderingViewClass:@"<YOUR_ADUNIT_ID_HERE>" renderingViewClass:[NativeAdView class]];

}
- (void)viewWillAppear:(BOOL)animated {
    [super viewWillAppear:animated];
    // native ad factory
    [[NativeAdFactory sharedInstance] addDelegate:self];
    [[NativeAdFactory sharedInstance] loadAd:@"<YOUR_ADUNIT_ID_HERE>"];
}

- (void)viewWillDisappear:(BOOL)animated {
    [super viewWillDisappear:animated];
    [[NativeAdFactory sharedInstance] removeDelegate:self];
}

#pragma mark - Native Ad Factory
- (void)onSuccess:(NSString *)adUnitId nativeAd:(MPNativeAd *)nativeAd {
    if([adUnitId isEqualToString:@"<YOUR_ADUNIT_ID_HERE>"]) {
        self.nativeAd = nativeAd;
        self.nativeAd.delegate = self;
            
        nativeAdView = [[NativeAdFactory sharedInstance] getNativeAdView:@"<YOUR_ADUNIT_ID_HERE>"];
        nativeAdView.frame = CGRectMake(0,
                                      280,
                                      [[UIScreen mainScreen].bounds.size.width,
                                      (126.f));
            
        [self.view addSubview:nativeAdView];
    }
}

- (void)onFailure:(NSString *)adUnitId {
        
}

```
# Native Ad Integration (for using Ad Placer)
## Define the Layout of Your Ad
### YourNativeAdView.h
```Objective-C
@interface YourNativeAdView : UIView <MPNativeAdRendering>
        
@property (strong, nonatomic) UILabel *titleLabel;
@property (strong, nonatomic) UILabel *mainTextLabel;
@property (strong, nonatomic) UILabel *callToActionLabel;
@property (strong, nonatomic) UIImageView *iconImageView;
@property (strong, nonatomic) UIImageView *mainImageView;
@property (strong, nonatomic) UIImageView *privacyInformationIconImageView;
        
@end
```
### YoutNativeAdView.m
```Objective-C        
@implementation YourNativeAdView
        
...
        
- (void)layoutSubviews
{
    [super layoutSubviews];
    // layout your views
}

- (UILabel *)nativeMainTextLabel
{
    return self.mainTextLabel;
}

- (UILabel *)nativeTitleTextLabel
{
    return self.titleLabel;
}

- (UILabel *)nativeCallToActionTextLabel
{
    return self.callToActionLabel;
}

- (UIImageView *)nativeIconImageView
{
    return self.iconImageView;
}

- (UIImageView *)nativeMainImageView
{
    return self.mainImageView;
}

- (UIImageView *)nativePrivacyInformationIconImageView
{
    return self.privacyInformationIconImageView;
}
        
@end
```
### MyViewController.h
```Objective-C
@interface CollectionNativeViewController : UIViewController<UICollectionViewDelegate, UICollectionViewDataSource>

@property (weak, nonatomic) IBOutlet UICollectionView *nativeCollectionView;

@end
```
### MyViewController.m
```Objective-C
@interface CollectionNativeViewController ()

@property (nonatomic, strong) MPCollectionViewAdPlacer *placer;

@end

...

- (void)viewDidLoad {
    [super viewDidLoad];

    ...
    // register renderingViewClass
    [[NativeAdFactory sharedInstance] setRenderingViewClass:<YOUR_ADUNIT_ID_HERE> renderingViewClass:[NativeAdView class]];  
  
    self.placer = [[NativeAdFactory sharedInstance] getCollectionViewAdPlacer:@"<YOUR_ADUNIT_ID_HERE>"
                                                               collectionView:self.mainCollectionView
                                                               viewController:self
                                                              viewSizeHandler:^CGSize(CGFloat maximumWidth) {
                                                                  CGFloat width = [UIScreen mainScreen].bounds.size.width;
                                                                  return CGSizeMake(width, floor(width * 0.5225));
                                                              }];
	    
    [self.placer loadAdsForAdUnitID:@"<YOUR_ADUNIT_ID_HERE>"];
}
```
# Rewarded Video Integration
## AdMob
### AppDelegate

```Objective-C
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // Override point for customization after application launch.
    [GADMobileAds configureWithApplicationID:@"<YOUR APP ID HERE>"];
    
    return YES;
}
```
### MyViewController.m

```Objective-C
@import GoogleMobileAds;
@import VungleAdapter;

@interface ADXAdMobRewardViewController () <GADRewardBasedVideoAdDelegate>

@end

@implementation ADXAdMobRewardViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading the view.
    
    [GADRewardBasedVideoAd sharedInstance].delegate = self;
    [self loadAdAdMob];
}

- (void)loadAdAdMob {
    GADRequest *request = [GADRequest request];
    
    //*** GDPR
    if ([ADXGDPR.sharedInstance getConsentState] == ADXConsentStateDenied) {
        GADExtras *extras = [[GADExtras alloc] init];
        extras.additionalParameters = @{@"npa": @"1"};
        [request registerAdNetworkExtras:extras];
    }
    request.testDevices = @[ @"e527e0336ebd9354411d932aa50910ca" ];
    [[GADRewardBasedVideoAd sharedInstance] loadRequest:request
                                           withAdUnitID:"<YOUR AD UNIT ID HERE>"];
}

- (IBAction)selectShowAd:(id)sender {
    
    if ([[GADRewardBasedVideoAd sharedInstance] isReady]) {
        NSLog(@"isReady");
        [[GADRewardBasedVideoAd sharedInstance] presentFromRootViewController:self];
    } else {
        NSLog(@"isNOTReady");
        [self loadAdAdMob];
    }
}

#pragma mark - GADRewardBasedVideoAdDelegate

- (void)rewardBasedVideoAd:(GADRewardBasedVideoAd *)rewardBasedVideoAd didRewardUserWithReward:(GADAdReward *)reward {
    NSString *rewardMessage = [NSString stringWithFormat:@"Reward received %@ , amount %lf"
                               , rewardBasedVideoAd.adNetworkClassName
                               , [reward.amount doubleValue]];
    NSLog(@"rewardMessage : %@", rewardMessage);
}

- (void)rewardBasedVideoAdDidReceiveAd:(GADRewardBasedVideoAd *)rewardBasedVideoAd {
    NSLog(@"Reward based video ad is received.[%@]", rewardBasedVideoAd.adNetworkClassName);
}

- (void)rewardBasedVideoAdDidOpen:(GADRewardBasedVideoAd *)rewardBasedVideoAd {
    NSLog(@"Opened reward based video ad. [%@]", rewardBasedVideoAd.adNetworkClassName);
}

- (void)rewardBasedVideoAdDidStartPlaying:(GADRewardBasedVideoAd *)rewardBasedVideoAd {
    NSLog(@"Reward based video ad started playing.[%@]", rewardBasedVideoAd.adNetworkClassName);
}

- (void)rewardBasedVideoAdDidCompletePlaying:(GADRewardBasedVideoAd *)rewardBasedVideoAd {
    NSLog(@"Reward based video ad has completed. [%@]", rewardBasedVideoAd.adNetworkClassName);
}

- (void)rewardBasedVideoAdDidClose:(GADRewardBasedVideoAd *)rewardBasedVideoAd {
    NSLog(@"Reward based video ad is closed. [%@]", rewardBasedVideoAd.adNetworkClassName);
}

- (void)rewardBasedVideoAdWillLeaveApplication:(GADRewardBasedVideoAd *)rewardBasedVideoAd {
    NSLog(@"Reward based video ad will leave application. [%@]", rewardBasedVideoAd.adNetworkClassName);
}

- (void)rewardBasedVideoAd:(GADRewardBasedVideoAd *)rewardBasedVideoAd
    didFailToLoadWithError:(NSError *)error {
    NSLog(@"Reward based video ad failed to load. [%@]", rewardBasedVideoAd.adNetworkClassName);
}
```

## MoPub
### MyViewController.m
```Objective-C
#import <MoPub.h>

@interface ADXRewardViewController () <MPRewardedVideoDelegate>

@end

@implementation ADXRewardViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading the view.
    
    [MPRewardedVideo setDelegate:self forAdUnitId:<YOUR AD UNIT ID HERE>];
    [MPRewardedVideo loadRewardedVideoAdWithAdUnitID:<YOUR AD UNIT ID HERE> withMediationSettings:nil];
}

- (IBAction)selectShowAd:(id)sender {
    
    if ([MPRewardedVideo hasAdAvailableForAdUnitID:<YOUR AD UNIT ID HERE>]) {
        [MPRewardedVideo presentRewardedVideoAdForAdUnitID:<YOUR AD UNIT ID HERE> fromViewController:self withReward:nil customData:nil];
    } else {
        [MPRewardedVideo loadRewardedVideoAdWithAdUnitID:<YOUR AD UNIT ID HERE> withMediationSettings:nil];
    }
}

#pragma mark - MPRewardedVideoDelegate

- (void)rewardedVideoAdDidLoadForAdUnitID:(NSString *)adUnitID {
    NSLog(@"adUnitID : %@", adUnitID);
}

- (void)rewardedVideoAdDidFailToLoadForAdUnitID:(NSString *)adUnitID error:(NSError *)error {
    NSLog(@"adUnitID : %@\nerror : %@", adUnitID, error.localizedDescription);
}

- (void)rewardedVideoAdDidExpireForAdUnitID:(NSString *)adUnitID {
    NSLog(@"adUnitID : %@", adUnitID);
}

- (void)rewardedVideoAdDidFailToPlayForAdUnitID:(NSString *)adUnitID error:(NSError *)error {
    NSLog(@"adUnitID : %@\n error : %@", adUnitID, error.localizedDescription);
}

- (void)rewardedVideoAdWillAppearForAdUnitID:(NSString *)adUnitID {
    NSLog(@"adUnitID : %@", adUnitID);
}

- (void)rewardedVideoAdDidAppearForAdUnitID:(NSString *)adUnitID {
    NSLog(@"adUnitID : %@", adUnitID);
}

- (void)rewardedVideoAdWillDisappearForAdUnitID:(NSString *)adUnitID {
    NSLog(@"adUnitID : %@", adUnitID);
}

- (void)rewardedVideoAdDidDisappearForAdUnitID:(NSString *)adUnitID {
    NSLog(@"adUnitID : %@", adUnitID);
}

- (void)rewardedVideoAdDidReceiveTapEventForAdUnitID:(NSString *)adUnitID {
    NSLog(@"adUnitID : %@", adUnitID);
}

- (void)rewardedVideoAdWillLeaveApplicationForAdUnitID:(NSString *)adUnitID {
    NSLog(@"adUnitID : %@", adUnitID);
}

- (void)rewardedVideoAdShouldRewardForAdUnitID:(NSString *)adUnitID reward:(MPRewardedVideoReward *)reward {
    NSLog(@"adUnitID : %@\n reward : %@", adUnitID, reward.currencyType);
}
```