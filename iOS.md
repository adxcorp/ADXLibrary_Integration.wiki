


# Getting started with the ADXLibrary
If you want to integrate ADXLibrary, please contact to join@adxcorp.kr

## Latest ADXLibrary

    Version : 1.4.3

    Release Date : 2018/04/14

## Install git-lfs
    1) git-lfs install
    brew install git-lfs

    2) please put this command at your project folder
    git lfs install

## Podfile
    pod 'ADXLibrary', :git => 'https://please:contact@github.com/adxcorp/ADXLibrary_iOS.git'

## Project Setting

### Info.plist
        <key>NSAppTransportSecurity</key>
        <dict>
                <key>NSAllowsArbitraryLoads</key>
                <true/>
        </dict>

### Build Settings
        Enable Bitcode = NO

# Add test device
**If you are using AdMob Mediation Rewarded Video, please add test device follow next description during development.**

If you are include AdMob Rewarded Video code in your project, you can see this log after run application. 

#### - iOS
     <Google> To get test ads on this device, call:
     request.testDevices = @[ "2077ef9a63d2b398840261c8221a0c9b" ];

This test device ID copy and add request. 
```Objective-C
GADRequest *request = [GADRequest request];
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
MPAdViewDelegate includes a variety of optional callbacks you can use to be notified of events, e.g. when an ad has successfully loaded, or when the ad is about to present or dismiss a modal view. Check out the MPAdViewDelegate protocol in MPAdview.h for a list of these methods.

## Handling rotation
If your application supports rotation, you can opt to forward orientation changes to the adView by calling -rotateToOrientation:. In some cases (e.g. iAd), the ad content may change its size upon rotation. To handle these cases properly, you will need to forward the orientation change, as well as resize and reposition.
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
MPInterstitialAdControllerDelegate includes a variety of optional callbacks tthat you can use to be notified of events, e.g. when an interstitial has successfully loaded, or when an interstitial is about to appear. Check out the MPInterstitialAdControllerDelegate in [MPInterstitialAdController.h](https://github.com/mopub/mopub-ios-sdk/blob/master/MoPubSDK/MPInterstitialAdController.h) for a list of these methods.


# Native Ad Integration (for retrive View)
## AppDelegate
```Objective-C
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // Override point for customization after application launch.
        
    // register renderingViewClass
    [[NativeAdFactory sharedInstance] setRenderingViewClass:@"<YOUR_ADUNIT_ID_HERE>" renderingViewClass:[NativeAdView class]];
    // preload
    [[NativeAdFactory sharedInstance] preloadAd:@"<YOUR_ADUNIT_ID_HERE>"];
        
    return YES;
}
```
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
- (void)viewWillAppear:(BOOL)animated {
    // native ad factory
    [[NativeAdFactory sharedInstance] addDelegate:self];
        
    [[NativeAdFactory sharedInstance] loadAd:@"<YOUR_ADUNIT_ID_HERE>"];
}

- (void)viewWillDisappear:(BOOL)animated {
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
## AppDelegate
```Objective-C
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // Override point for customization after application launch.
        
    // register renderingViewClass
    [[NativeAdFactory sharedInstance] setRenderingViewClass:@"<YOUR_ADUNIT_ID_HERE>" renderingViewClass:[NativeAdView class]];
        
    return YES;
}
```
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

# Rewarded Video Ad Integration
If you want to use MoPub, use MoPub case, want to use AdMob, use AdMob case. 
## AppDelegate (Only AdMob)
```Objective-C
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // Override point for customization after application launch.
    [GADMobileAds configureWithApplicationID:@"<YOUR APP ID HERE>"];
    
    return YES;
}
```
### MyViewController.m
```Objective-C
#import <MoPub.h>

@import GoogleMobileAds;
@import VungleAdapter;

@interface ADXRewardViewController () <MPRewardedVideoDelegate, GADRewardBasedVideoAdDelegate>

@end

@implementation ADXRewardViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading the view.
    if (IS_MOPUB) {
        [self initMoPub];
    } else {
        [self initAdMob];
    }
}

- (void)initAdMob {
    [GADRewardBasedVideoAd sharedInstance].delegate = self;
    [self loadAdMob];
}

- (void)initMoPub {
    [[MoPub sharedInstance] initializeRewardedVideoWithGlobalMediationSettings:nil delegate:self];
    [MPRewardedVideo loadRewardedVideoAdWithAdUnitID:REWARDEDVIDEO_AD_UNIT_ID withMediationSettings:nil];
}

- (void)loadAdMob {
    GADRequest *request = [GADRequest request];
    VungleAdNetworkExtras *extras = [[VungleAdNetworkExtras alloc] init];
    
    NSMutableArray *placements = [[NSMutableArray
                                   alloc]initWithObjects:@"<VUNGLE PLACEMENT ID 01 HERE>", @"<VUNGLE PLACEMENT ID 02 HERE>", nil];
    extras.allPlacements = placements;
    [request registerAdNetworkExtras:extras];
    request.testDevices = @[ @"e527e0336ebd9354411d932aa50910ca" ];
    
    [[GADRewardBasedVideoAd sharedInstance] loadRequest:request
                                           withAdUnitID:@"<YOUR AD UNIT ID HERE>"];
}

- (IBAction)selectShowAd:(id)sender {
    
    if (IS_MOPUB) {
        if ([MPRewardedVideo hasAdAvailableForAdUnitID:REWARDEDVIDEO_AD_UNIT_ID]) {
            [MPRewardedVideo presentRewardedVideoAdForAdUnitID:REWARDEDVIDEO_AD_UNIT_ID fromViewController:self withReward:nil customData:nil];
        } else {
            [MPRewardedVideo loadRewardedVideoAdWithAdUnitID:REWARDEDVIDEO_AD_UNIT_ID withMediationSettings:nil];
        }
    } else {
        if ([[GADRewardBasedVideoAd sharedInstance] isReady]) {
            NSLog(@"isReady");
            [[GADRewardBasedVideoAd sharedInstance] presentFromRootViewController:self];
        } else {
            NSLog(@"isNOTReady");
            [self loadAdAdMob];
        }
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