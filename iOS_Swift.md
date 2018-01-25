# Getting started with the ADXLibrary
가입을 원하시면 join@adxcorp.kr로 연락 부탁 드립니다.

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