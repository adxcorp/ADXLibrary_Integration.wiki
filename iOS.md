# Getting started with the ADXLibrary
If you want to integrate ADXLibrary, please contact to join@adxcorp.kr

## Podfile
    pod 'ADXLibrary', :git => 'https://please:contact@github.com/adxcorp/ADXLibrary_iOS.git'


# Banner Integration
## MyViewController.h
    #import "MPAdView.h"

    @interface MyViewController : UIViewController <MPAdViewDelegate>

    @property (nonatomic) MPAdView *adView;

    @end

## MyViewController.m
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

## Receiving Additional Delegate Callbacks
MPAdViewDelegate includes a variety of optional callbacks you can use to be notified of events, e.g. when an ad has successfully loaded, or when the ad is about to present or dismiss a modal view. Check out the MPAdViewDelegate protocol in MPAdview.h for a list of these methods.

## Handling rotation
If your application supports rotation, you can opt to forward orientation changes to the adView by calling -rotateToOrientation:. In some cases (e.g. iAd), the ad content may change its size upon rotation. To handle these cases properly, you will need to forward the orientation change, as well as resize and reposition.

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

# Interstitial Integration
## MyViewController.h
    #import "MPInterstitialAdController.h"

    @interface MyViewController : UIViewController <MPInterstitialAdControllerDelegate>

    @property (nonatomic, retain) MPInterstitialAdController *interstitial;

    @end

## MyViewController.m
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

## Receiving optional delegate callbacks
MPInterstitialAdControllerDelegate includes a variety of optional callbacks tthat you can use to be notified of events, e.g. when an interstitial has successfully loaded, or when an interstitial is about to appear. Check out the MPInterstitialAdControllerDelegate in [MPInterstitialAdController.h](https://github.com/mopub/mopub-ios-sdk/blob/master/MoPubSDK/MPInterstitialAdController.h) for a list of these methods.


# Native Ad Integration (for retrive View)
## AppDelegate
    - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
        // Override point for customization after application launch.
        
        // register renderingViewClass
        [[NativeAdFactory sharedInstance] setRenderingViewClass:@"YOUR_AD_UNIT" renderingViewClass:[NativeAdView class]];
        // preload
        [[NativeAdFactory sharedInstance] preloadAd:@"YOUR_AD_UNIT"];
        
        return YES;
    }

## Define the Layout of Your Ad
### YourNativeAdView.h
    @interface YourNativeAdView : UIView <MPNativeAdRendering>
        
    @property (strong, nonatomic) UILabel *titleLabel;
    @property (strong, nonatomic) UILabel *mainTextLabel;
    @property (strong, nonatomic) UILabel *callToActionLabel;
    @property (strong, nonatomic) UIImageView *iconImageView;
    @property (strong, nonatomic) UIImageView *mainImageView;
    @property (strong, nonatomic) UIImageView *privacyInformationIconImageView;
        
    @end

### YoutNativeAdView.m
    // YourNativeAdView.m
        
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

### MyViewController.m
    - (void)viewWillAppear:(BOOL)animated {
        // native ad factory
        [[NativeAdFactory sharedInstance] addDelegate:self];
        
        [[NativeAdFactory sharedInstance] loadAd:@"9ab55b93573b43869da0c47bd0780cd1"];
    }

    - (void)viewWillDisappear:(BOOL)animated {
        [[NativeAdFactory sharedInstance] removeDelegate:self];
    }

    #pragma mark - Native Ad Factory
    - (void)onSuccess:(NSString *)adUnitId nativeAd:(MPNativeAd *)nativeAd {
        if([adUnitId isEqualToString:@"9ab55b93573b43869da0c47bd0780cd1"]) {
            self.nativeAd = nativeAd;
            self.nativeAd.delegate = self;
            
            nativeAdView = [[NativeAdView alloc] initWithFrame:CGRectMake(0,
                                                                          0,
                                                                          [[UIScreen mainScreen]applicationFrame].size.width,
                                                                          (126.f))];
            nativeAdView.backgroundColor = [UIColor blueColor];
            [[nativeAdView subviews] makeObjectsPerformSelector:@selector(removeFromSuperview)];
            UIView *adView = [[NativeAdFactory sharedInstance] getNativeAdView:@"9ab55b93573b43869da0c47bd0780cd1"];
            [nativeAdView addSubview:adView];
            adView.frame = CGRectMake(0,
                                      280,
                                      [[UIScreen mainScreen]applicationFrame].size.width,
                                      (126.f));
            
            [self.view addSubview:adView];
            
        }
    }

    - (void)onFailure:(NSString *)adUnitId {
        
    }


# Native Ad Integration (for using Ad Placer)
## AppDelegate
    - (BOOL)application:(UIApplication *)application didFinishLaunchingWithOptions:(NSDictionary *)launchOptions {
        // Override point for customization after application launch.
        
        // register renderingViewClass
        [[NativeAdFactory sharedInstance] setRenderingViewClass:@"YOUR_AD_UNIT" renderingViewClass:[NativeAdView class]];
        
        return YES;
    }

## Define the Layout of Your Ad
### YourNativeAdView.h
    @interface YourNativeAdView : UIView <MPNativeAdRendering>
        
    @property (strong, nonatomic) UILabel *titleLabel;
    @property (strong, nonatomic) UILabel *mainTextLabel;
    @property (strong, nonatomic) UILabel *callToActionLabel;
    @property (strong, nonatomic) UIImageView *iconImageView;
    @property (strong, nonatomic) UIImageView *mainImageView;
    @property (strong, nonatomic) UIImageView *privacyInformationIconImageView;
        
    @end

### YoutNativeAdView.m
    // YourNativeAdView.m
        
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

### MyViewController.h
	@interface CollectionNativeViewController : UIViewController<UICollectionViewDelegate, UICollectionViewDataSource>

	@property (weak, nonatomic) IBOutlet UICollectionView *nativeCollectionView;

	@end

### MyViewController.m
	@interface CollectionNativeViewController ()

	@property (nonatomic, strong) MPCollectionViewAdPlacer *placer;

	@end

        ...

	- (void)viewDidLoad {
	    [super viewDidLoad];

	    ...
	    
	    self.placer = [[NativeAdFactory sharedInstance] getCollectionViewAdPlacer:@"YOUR_AD_UNIT" collectionView:self.nativeCollectionView viewController:self viewSizeHandler:^CGSize(CGFloat maximumWidth) {
	        CGFloat width = CGRectGetWidth(self.nativeCollectionView.bounds);
	        return CGSizeMake(width, floor(width * 0.5225));
	    }];
	    
	    [self.placer loadAdsForAdUnitID:@"YOUR_AD_UNIT"];
	}