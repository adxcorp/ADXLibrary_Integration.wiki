# Banner Integration

## 1) Banner Ad 구현
### MyViewController.h
```Objective-C
#import "MPAdView.h"

@interface MyViewController : UIViewController <MPAdViewDelegate>

@property (nonatomic) MPAdView *adView;

@end
```
### MyViewController.m
```Objective-C
#import "MyViewController.h"

@implementation MyViewController

- (void)viewDidLoad {
    [super viewDidLoad];

    self.adView = [[MPAdView alloc] initWithAdUnitId:@"<YOUR_ADUNIT_ID_HERE>"
                                                     size:MOPUB_BANNER_SIZE];
    self.adView.delegate = self;
    self.adView.frame = CGRectMake((self.view.bounds.size.width - MOPUB_BANNER_SIZE.width) / 2, 
                                  self.view.bounds.size.height - MOPUB_BANNER_SIZE.height,
                                  MOPUB_BANNER_SIZE.width, MOPUB_BANNER_SIZE.height);
    [self.view addSubview:self.adView];
    [self.adView loadAd];
    
}

#pragma mark - <MPAdViewDelegate>
- (UIViewController *)viewControllerForPresentingModalView {
    return self;
}
...
@end
```
## 2) Delegate Method
MPAdViewDelegate에는 광고가 성공적으로 로드 되었을 때나 modal view가 present 되거나 dismiss 될 때 등, 여러가지 이벤트 callback이 존재합니다. MPAdview.h의 MPAdViewDelegate protocol을 확인해보시면 이러한 callback method의 리스트를 확인하실 수 있습니다. 필요에 따라 사용해주세요.

## 3) Handling rotation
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