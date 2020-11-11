# AdMob Rewarded Video Ad Integration

**Rewarded Video load에 시간이 걸릴 수 있으니, 미리 load 해두신 다음 사용하시는 것을 권장드립니다.**

1. 광고를 로드하기 전에 앱에서 GADMobileAds.sharedInstance의 ```startWithCompletionHandler:``` 메소드를 호출하여 AdMob 광고 SDK를 초기화
2. GADRewardedAdDelegate delegate 추가 
3. GADRequest를 생성하여 GDPR 관련 설정이 필요할 경우 extra로 npa 데이터를 추가 (ADXConsentStateDenied 상태일 때만 npa 를 '1' 로 추가해주시면 됩니다.)
4. GADRewardedAd 의 ```loadRequest: completionHandler:```로 광고 로드
5. GADRewardedAd 의 ```isReady```로 표시 할 광고가 있는지 확인 후, ```presentFromRootViewController: delegate:```로 리워드 비디오 노출
6. 광고 시청을 모두 완료하면 ```rewardedAd: userDidEarnReward:```가 호출 되므로, ```rewardedAd: userDidEarnReward:```가 호출 된 경우에 리워드 지급 처리

### AppDelegate

```Objective-C
- (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
    // Override point for customization after application launch.
    [[GADMobileAds sharedInstance] startWithCompletionHandler:nil];
    
    return YES;
}
```
### MyViewController.m

```Objective-C
@import GoogleMobileAds;
@import VungleAdapter;

@interface ADXAdMobRewardViewController () <GADRewardedAdDelegate>

@end

@implementation ADXAdMobRewardViewController

- (void)viewDidLoad {
    [super viewDidLoad];
    // Do any additional setup after loading the view.
    
    self.rewardedAd = [self createAndLoadRewardedAd];
}

- (GADRewardedAd *)createAndLoadRewardedAd {
  GADRewardedAd *rewardedAd = [[GADRewardedAd alloc]
      initWithAdUnitID:@"<YOUR AD UNIT ID HERE>"];
                               
  GADRequest *request = [GADRequest request];
  //*** GDPR
  if ([ADXGDPR.sharedInstance getConsentState] == ADXConsentStateDenied) {
        GADExtras *extras = [[GADExtras alloc] init];
        extras.additionalParameters = @{@"npa": @"1"};
        [request registerAdNetworkExtras:extras];
  }
  request.testDevices = @[ @"e527e0336ebd9354411d932aa50910ca" ];
    
  [rewardedAd loadRequest:request completionHandler:^(GADRequestError * _Nullable error) {
    if (error) {
      // Handle ad failed to load case.
    } else {
      // Ad successfully loaded.
    }
  }];
  return rewardedAd;
}

- (IBAction)selectShowAd:(id)sender {
    if (self.rewardedAd.isReady) {
      [self.rewardedAd presentFromRootViewController:self delegate:self];
    } else {
      NSLog(@"Ad wasn't ready");
      self.rewardedAd = [self createAndLoadRewardedAd];
    }
}

#pragma mark - GADRewardedAdDelegate

/// Tells the delegate that the user earned a reward.
- (void)rewardedAd:(GADRewardedAd *)rewardedAd userDidEarnReward:(GADAdReward *)reward {
  // TODO: Reward the user.
  NSLog(@"rewardedAd:userDidEarnReward:");
}

/// Tells the delegate that the rewarded ad was presented.
- (void)rewardedAdDidPresent:(GADRewardedAd *)rewardedAd {
  NSLog(@"rewardedAdDidPresent:");
}

/// Tells the delegate that the rewarded ad failed to present.
- (void)rewardedAd:(GADRewardedAd *)rewardedAd didFailToPresentWithError:(NSError *)error {
  NSLog(@"rewardedAd:didFailToPresentWithError");
}

/// Tells the delegate that the rewarded ad was dismissed.
- (void)rewardedAdDidDismiss:(GADRewardedAd *)rewardedAd {
  NSLog(@"rewardedAdDidDismiss:");
    
  self.rewardedAd = [self createAndLoadRewardedAd];
}
```

# MoPub Rewarded Video Ad Integration

**Rewarded Video load에 시간이 걸릴 수 있으니, 미리 load 해두신 다음 사용하시는 것을 권장드립니다.**

1. MPRewardedVideo에 App ID와 delegate 추가
2. MPRewardedVideo 의 ```loadRewardedVideoAdWithAdUnitID:```로 광고 로드
5. 광고 로드가 완료되면 ```rewardedVideoAdDidLoadForAdUnitID:``` 호출
6. MPRewardedVideo 의 ```hasAdAvailableForAdUnitID:```로 표시 할 광고가 있는지 확인 후, ```presentRewardedVideoAdForAdUnitID:```로 리워드 비디오 노출
7. 광고 시청을 모두 완료하면 ```rewardedVideoAdShouldRewardForAdUnitID:reward:```가 호출 되므로, ```rewardedVideoAdShouldRewardForAdUnitID:reward:```가 호출 된 경우에 리워드 지급 처리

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