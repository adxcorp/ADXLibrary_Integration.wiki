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