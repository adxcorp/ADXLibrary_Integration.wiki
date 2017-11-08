# Getting started with the ADXLibrary
가입을 원하시면 join@adxcorp.kr로 연락 부탁 드립니다.

## Podfile
    pod 'ADXLibrary', :git => 'https://please:contact@github.com/adxcorp/ADXLibrary_iOS.git'

## Framework 포함
Link Binary With Libraries 옵션에 ADXLibrary 밑의 Frameworks 중, FBAudienceNetwork.framework을 제외한 나머지 라이브러리들을 추가합니다.

# Banner Integration
## MyViewController.swift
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
            
            mopubAdView = MPAdView(adUnitId: "ADUNIT_ID", size: MOPUB_BANNER_SIZE)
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

## Receiving Additional Delegate Callbacks
추가로 제공되는 콜백의 경우 MPAdViewDelegate를 참고하시면 됩니다.

# Interstitial Integration
## MyViewController.swift
    class ViewController: UIViewController {
        fileprivate var mopubInterstitial : MPInterstitialAdController!

        override func viewDidLoad() {
            super.viewDidLoad()
            loadInterstitial()
        }
    }


    extension ViewController : MPInterstitialAdControllerDelegate {
        func loadInterstitial() {
            mopubInterstitial = MPInterstitialAdController(forAdUnitId: "ADUNIT_ID")
            mopubInterstitial.delegate = self
            
            mopubInterstitial.loadAd()
        }
        
        func showInterstitial() {
            if(mopubInterstitial.ready) {
                mopubInterstitial.show(from: self);
            }
        }
        
        func interstitialDidLoadAd(_ interstitial: MPInterstitialAdController!) {
            print("interstitialDidLoadAd")
        }
    }

## Receiving optional delegate callbacks
추가로 제공되는 콜백의 경우 MPInterstitialAdControllerDelegate를 참고하시면 됩니다.