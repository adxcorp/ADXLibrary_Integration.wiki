# AdMob Rewarded Video Ad Integration

**Loading Rewarded Video Ads take some time. It is recommended that you pre-load it before using it.**

1. Configure ```GADMobileAds``` using App ID
2. Add ```GADRewardBasedVideoAd``` delegate 
3. Create ```GADRequest```. If you require GDPR consent, add ```npa``` data as extra (Set ```npa``` to '1' only when state is ```ADXConsentStateDenied```)
4. Call ```GADRewardBasedVideoAd```'s ```loadRequest: withAdUnitID:``` to load ad
5. ```rewardBasedVideoAdDidReceiveAd:``` gets called when ad has been loaded
6. Check if ad is available by calling ```GADRewardBasedVideoAd```'s ```isReady``` then call ```presentFromRootViewController:``` to show rewarded video ad
7. When rewarded video ad has finished playing, ```rewardBasedVideoAd: didRewardUserWithReward:``` gets called.  Once the callback gets called, then you may proceed to reward the user.

### AppDelegatex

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

# MoPub Rewarded Video Ad Integration

**Loading Rewarded Video Ads take some time. It is recommended that you pre-load it before using it.**

1. Add delegate to ```MPRewardedVideo```
2. Call ```MPRewardedVideo```'s ```loadRewardedVideoAdWithAdUnitID:``` to load ad
3. ```rewardedVideoAdDidLoadForAdUnitID:``` gets called when ad has been loaded
4. Call ```MPRewardedVideo```'s ```hasAdAvailableForAdUnitID:``` to make sure there is an ad to display then call ```presentRewardedVideoAdForAdUnitID:``` to show rewarded video ad
5. When rewarded video ad has finished playing, ```rewardedVideoAdShouldRewardForAdUnitID:reward:``` gets called. Once the callback gets called, then you may proceed to reward the user.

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
