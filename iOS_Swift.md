# Getting started with the ADXLibrary
가입을 원하시면 join@adxcorp.kr로 연락 부탁 드립니다.

## Latest ADXLibrary

    Version : 1.4.4

    Release Date : 2018/05/23

## Install git-lfs
    1) git-lfs install
    brew install git-lfs

    2) please put this command at your project folder
    git lfs install

## Podfile
    pod 'ADXLibrary', :git => 'https://please:contact@github.com/adxcorp/ADXLibrary_iOS.git', :tag => '1.4.4'

## Project Setting

### Info.plist
    <key>NSAppTransportSecurity</key>
    <dict>
        <key>NSAllowsArbitraryLoads</key>
        <true/>
    </dict>

### Build Settings
    Enable Bitcode = NO

### Pods ADXLibrary Target Build Settings
    Other Linker Flags = add -ObjC 

### Framework 포함
Link Binary With Libraries 옵션에 ADXLibrary 밑의 Frameworks 중, FBAudienceNetwork.framework을 제외한 나머지 라이브러리들을 추가합니다.

# Add test device
**AdMob Rewarded Video를 사용하신다면 개발중에는 반드시 아래 내용을 따라 테스트 디바이스를 등록하여 진행해주시기 바랍니다.**

AdMob Rewarded Video 코드가 포함된 Application을 실행하면 아래와 같은 로그가 출력됩니다. 

#### - iOS
     <Google> To get test ads on this device, call:
     request.testDevices = @[ "2077ef9a63d2b398840261c8221a0c9b" ];

이 device ID를 복사하여 테스트 디바이스로 등록해주시면 됩니다. 
```Swift
let request = GADRequest()
request.testDevices = ["2077ef9a63d2b398840261c8221a0c9b"]
```

# Banner Integration
## MyViewController.swift
```Swift
import MoPub

class ViewController: UIViewController {
    fileprivate var mopubAdView : MPAdView!

    override func viewDidLoad() {
        super.viewDidLoad()
        setupADBanner()
    }
}

extension ViewController : MPAdViewDelegate {
    //Banner
    func setupADBanner() {
        mopubAdView = MPAdView(adUnitId: "<YOUR_ADUNIT_ID_HERE>", size: MOPUB_BANNER_SIZE)
        mopubAdView.delegate = self
        var frame = mopubAdView.frame
        let size = mopubAdView.adContentViewSize()
            
        frame.origin = CGPoint(x: (UIScreen.main.bounds.width - size.width)/2,
                               y: UIScreen.main.bounds.height - size.height - UIApplication.shared.statusBarFrame.height)
        mopubAdView.frame = frame
        mopubAdView.loadAd()
            
    }

    // MARK: - MPAdViewDelegate
    func viewControllerForPresentingModalView() -> UIViewController! {
        return self
    }
        
    func adViewDidLoadAd(_ view: MPAdView!) {
        print(view.description)
    }
}
```
## Receiving Additional Delegate Callbacks
추가로 제공되는 콜백의 경우 MPAdViewDelegate를 참고하시면 됩니다.

# Interstitial Integration
## MyViewController.swift
```Swift
class ViewController: UIViewController {
    fileprivate var mopubInterstitial : MPInterstitialAdController!

    override func viewDidLoad() {
        super.viewDidLoad()
        loadInterstitial()
    }
}


extension ViewController : MPInterstitialAdControllerDelegate {
    func loadInterstitial() {
        mopubInterstitial = MPInterstitialAdController(forAdUnitId: "<YOUR_ADUNIT_ID_HERE>")
        mopubInterstitial.delegate = self
        mopubInterstitial.loadAd()
    }
        
    func showInterstitial() {
        if(mopubInterstitial.ready) {
            mopubInterstitial.show(from: self);
        }
    }
        
    func interstitialDidLoadAd(_ interstitial: MPInterstitialAdController!) {
       
    }
}
```
## Receiving optional delegate callbacks
추가로 제공되는 콜백의 경우 MPInterstitialAdControllerDelegate를 참고하시면 됩니다.

#  AppWall Integration
### AppWall Initialize and Preload
```Swift
override func viewDidLoad() {
    super.viewDidLoad()
        
    AppWallFactory.init("<YOUR_APP_ID>", adUnitId: "<YOUR_ADUNIT_ID>")
    AppWallFactory.preloadAppWall()
}
```
### AppWall Show
```Swift
@IBAction func selectShowAd(_ sender: Any) {
    AppWallFactory.showAppWall(self)
}
```

# Native Ad Integration (for retrive View)
## AppDelegate.swift
```Swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {

    NativeAdFactory.sharedInstance().setRenderingViewClass(<YOUR_ADUNIT_ID_HERE>, renderingViewClass: NativeAdView.self)
    return true
}
```
## Define the Layout of Your Ad
## NativeAdView.swift
```Swift
import MoPub;

class NativeAdView: UIView, MPNativeAdRendering {

    @IBOutlet var contentsView: UIView!
    
    @IBOutlet var titleLabel: UILabel!
    @IBOutlet var mainTextLabel: UILabel!
    @IBOutlet var callToActionLabel: UILabel!
    @IBOutlet var iconImageView: UIImageView!
    @IBOutlet var privacyInformationIconImageView: UIImageView!
    @IBOutlet var mainImageView: UIImageView!

    ...

    override func layoutSubviews () {
        super.layoutSubviews()
    }

    func nativeMainTextLabel() -> UILabel {
        return self.mainTextLabel
    }
    
    func nativeTitleTextLabel() -> UILabel {
        return self.titleLabel
    }
    
    func nativeCallToActionTextLabel() -> UILabel {
        return self.callToActionLabel
    }
    
    func nativeIconImageView() -> UIImageView {
        return self.iconImageView
    }
    
    func nativeMainImageView() -> UIImageView {
        return self.mainImageView
    }
    
    func nativePrivacyInformationIconImageView() -> UIImageView {
        return self.privacyInformationIconImageView
    }
}
```
### MyViewController.swift
```Swift
import MoPub
import ADXLibrary

class MyViewController: UIViewController, NativeAdFactoryDelegate, MPNativeAdDelegate {

    var nativeAd:MPNativeAd?
    
    override func viewWillDisappear(_ animated: Bool) {
        super.viewWillDisappear(animated)
        NativeAdFactory.sharedInstance().remove(self)
    }
    
    override func viewWillAppear(_ animated: Bool) {
        super.viewWillAppear(animated)
        
        NativeAdFactory.sharedInstance().add(self)
        NativeAdFactory.sharedInstance().loadAd(NATIVE_AD_UNIT_ID)
    }

    ...
    
    func viewControllerForPresentingModalView() -> UIViewController! {
        return self
    }

    func onSuccess(_ adUnitId: String!, nativeAd: MPNativeAd!) {
        if (adUnitId == NATIVE_AD_UNIT_ID) {
            self.nativeAd = nativeAd
            self.nativeAd?.delegate = self

            let nativeAdView = NativeAdFactory.sharedInstance().getNativeAdView(NATIVE_AD_UNIT_ID)
            nativeAdView?.frame = CGRect(x: (UIScreen.main.bounds.width - 300.0)/2
                , y: 100.0
                , width: 300.0
                , height: 200.0)
            self.view.addSubview(nativeAdView!)
        } else {

        }
    }
    
    func onFailure(_ adUnitId: String!) {
        
    }
}
```
# Native Ad Integration (for using Ad Placer)
## AppDelegate.swift
```Swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {

    NativeAdFactory.sharedInstance().setRenderingViewClass(<YOUR_ADUNIT_ID_HERE>, renderingViewClass: NativeAdView.self)
    return true
}
```
## Define the Layout of Your Ad
### NativeAdView.swift
```Swift
import MoPub

class NativeAdView: UIView, MPNativeAdRendering {
    @IBOutlet var contentsView: UIView!
    
    @IBOutlet var titleLabel: UILabel!
    @IBOutlet var mainTextLabel: UILabel!
    @IBOutlet var callToActionLabel: UILabel!
    @IBOutlet var iconImageView: UIImageView!
    @IBOutlet var privacyInformationIconImageView: UIImageView!
    @IBOutlet var mainImageView: UIImageView!

    ...

    override func layoutSubviews () {
        super.layoutSubviews()
    }

    func nativeMainTextLabel() -> UILabel {
        return self.mainTextLabel
    }
    
    func nativeTitleTextLabel() -> UILabel {
        return self.titleLabel
    }
    
    func nativeCallToActionTextLabel() -> UILabel {
        return self.callToActionLabel
    }
    
    func nativeIconImageView() -> UIImageView {
        return self.iconImageView
    }
    
    func nativeMainImageView() -> UIImageView {
        return self.mainImageView
    }
    
    func nativePrivacyInformationIconImageView() -> UIImageView {
        return self.privacyInformationIconImageView
    }
}
```
### MyViewController.swift
```Swift
import UIKit
import ADXLibrary

class MyViewController: UIViewController, UICollectionViewDataSource, UICollectionViewDelegate {
    
    @IBOutlet var mainCollectionView: UICollectionView!
    var placer : MPCollectionViewAdPlacer!
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        self.placer = NativeAdFactory.sharedInstance().getCollectionViewAdPlacer(<YOUR_ADUNIT_ID_HERE>
            , collectionView: self.mainCollectionView
            , viewController: self
            , viewSizeHandler: { (maximumWidth) -> CGSize in
                let width : CGFloat
                width = UIScreen.main.bounds.size.width;
                return CGSize(width: width, height: floor(width * 0.5225))
        })
        
        self.placer.loadAds(forAdUnitID: <YOUR_ADUNIT_ID_HERE>)
        
    }

    ...    

    func collectionView(_ collectionView: UICollectionView, numberOfItemsInSection section: Int) -> Int {    
        return <ITEM_COUNT>;
    }
    
    func collectionView(_ collectionView: UICollectionView, cellForItemAt indexPath: IndexPath) -> UICollectionViewCell {
        
        let cell : UICollectionViewCell = collectionView.dequeueReusableCell(withReuseIdentifier: "<REUSE-IDENTIFIER>", for: indexPath)
        
        return cell
    }

    ...
}
```

# Rewarded Video Ad Integration
## AdMob
### AppDelegate
```Swift
func application(_ application: UIApplication, didFinishLaunchingWithOptions launchOptions: [UIApplicationLaunchOptionsKey: Any]?) -> Bool {

        GADRewardBasedVideoAd.sharedInstance().load(GADRequest(), withAdUnitID: "<YOUR APP ID HERE>")
        
        return true
    }
```
### MyViewController.m
```Swift
import GoogleMobileAds
import VungleAdapter

class ADXAdMobRewardViewController: UIViewController, GADRewardBasedVideoAdDelegate {

    override func viewDidLoad() {
        super.viewDidLoad()
        // Do any additional setup after loading the view.
        
        GADRewardBasedVideoAd.sharedInstance().delegate = self
    }
    @IBAction func selectShowAd(_ sender: Any) {
        
        if(GADRewardBasedVideoAd.sharedInstance().isReady) {
            GADRewardBasedVideoAd.sharedInstance().present(fromRootViewController: self)
        } else {
            let request = GADRequest()
            let extras = VungleAdNetworkExtras.init()
            let placements = NSArray.init(objects: "<VUNGLE PLACEMENT ID>", "<VUNGLE PLACEMENT ID>")
            
            let placementsArray = placements as NSArray as! [String]
            extras.allPlacements = placementsArray
            
            request.register(extras)
            request.testDevices = ["e527e0336ebd9354411d932aa50910ca"]
            
            GADRewardBasedVideoAd.sharedInstance().load(request, withAdUnitID: "<YOUR_ADUNIT_ID_HERE>")
        }
    }
    
    // MARK: - GADRewardBasedVideoAdDelegate
    
    func rewardBasedVideoAdDidOpen(_ rewardBasedVideoAd: GADRewardBasedVideoAd) {
        print("rewardBasedVideoAdDidOpen")
    }
    
    func rewardBasedVideoAdDidClose(_ rewardBasedVideoAd: GADRewardBasedVideoAd) {
        print("rewardBasedVideoAdDidClose")
    }
    
    func rewardBasedVideoAdDidReceive(_ rewardBasedVideoAd: GADRewardBasedVideoAd) {
        print("rewardBasedVideoAdDidReceive")
    }
    
    func rewardBasedVideoAdDidStartPlaying(_ rewardBasedVideoAd: GADRewardBasedVideoAd) {
        print("rewardBasedVideoAdDidStartPlaying")
    }
    
    func rewardBasedVideoAdWillLeaveApplication(_ rewardBasedVideoAd: GADRewardBasedVideoAd) {
        print("rewardBasedVideoAdWillLeaveApplication")
    }
    
    func rewardBasedVideoAd(_ rewardBasedVideoAd: GADRewardBasedVideoAd, didFailToLoadWithError error: Error) {
        print("rewardBasedVideoAd")
        print("error :", error)
    }
    
    func rewardBasedVideoAd(_ rewardBasedVideoAd: GADRewardBasedVideoAd, didRewardUserWith reward: GADAdReward) {
        print("rewardBasedVideoAd")
    }
```

## MoPub
### MyViewController.m
```Swift
import MoPub

class ADXRewardViewController: UIViewController, MPRewardedVideoDelegate {
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        MoPub.sharedInstance().initializeRewardedVideo(withGlobalMediationSettings: nil, delegate: self)
        MPRewardedVideo.loadAd(withAdUnitID: <YOUR_ADUNIT_ID_HERE>, withMediationSettings: nil)
    }
    
    @IBAction func selectShowAd(_ sender: Any) {
        if (MPRewardedVideo.hasAdAvailable(forAdUnitID: <YOUR_ADUNIT_ID_HERE>) == true) {
            MPRewardedVideo.presentAd(forAdUnitID: <YOUR_ADUNIT_ID_HERE>, from: self, with: nil)
        } else {
            MPRewardedVideo.loadAd(withAdUnitID: <YOUR_ADUNIT_ID_HERE>, withMediationSettings: nil)
        }
    }
    
    // MARK: - MPRewardedVideoDelegate
    
    func rewardedVideoAdDidLoad(forAdUnitID adUnitID: String!) {
        print("rewardedVideoAdDidLoad :", adUnitID)
    }
    
    func rewardedVideoAdDidAppear(forAdUnitID adUnitID: String!) {
        print("rewardedVideoAdDidAppear :", adUnitID)
    }

    func rewardedVideoAdDidExpire(forAdUnitID adUnitID: String!) {
        print("rewardedVideoAdDidExpire :", adUnitID)
    }
    
    func rewardedVideoAdWillAppear(forAdUnitID adUnitID: String!) {
        print("rewardedVideoAdWillAppear :", adUnitID)
    }
    
    func rewardedVideoAdDidDisappear(forAdUnitID adUnitID: String!) {
        print("rewardedVideoAdDidDisappear :", adUnitID)
    }
    
    func rewardedVideoAdWillDisappear(forAdUnitID adUnitID: String!) {
        print("rewardedVideoAdWillDisappear :", adUnitID)
    }
    
    func rewardedVideoAdDidReceiveTapEvent(forAdUnitID adUnitID: String!) {
        print("rewardedVideoAdDidReceiveTapEvent :", adUnitID)
    }
    
    func rewardedVideoAdWillLeaveApplication(forAdUnitID adUnitID: String!) {
        print("rewardedVideoAdWillLeaveApplication :", adUnitID)
    }
    
    func rewardedVideoAdDidFailToLoad(forAdUnitID adUnitID: String!, error: Error!) {
        print("rewardedVideoAdDidFailToLoad :", adUnitID)
        print("error :", error)
    }
    
    func rewardedVideoAdDidFailToPlay(forAdUnitID adUnitID: String!, error: Error!) {
        print("rewardedVideoAdDidFailToPlay :", adUnitID)
        print("error :", error)
    }
    
    func rewardedVideoAdShouldReward(forAdUnitID adUnitID: String!, reward: MPRewardedVideoReward!) {
        print("rewardedVideoAdShouldReward :", adUnitID)
        print("reward :", reward.currencyType)
    }
    
```