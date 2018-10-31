# Getting started with the ADXLibrary
가입을 원하시면 join@adxcorp.kr로 연락 부탁 드립니다.

## 0) Latest ADXLibrary

    Version : 1.4.4

    Release Date : 2018/05/23

## 1) Using Cocoapods
### Podfile
    pod 'ADXLibrary', :git => 'https://please:contact@github.com/adxcorp/ADXLibrary_iOS.git', :tag => '1.4.4'

### Install git-lfs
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

### Pods ADXLibrary Target Build Settings
    Other Linker Flags = add -ObjC 

### Framework 포함
Link Binary With Libraries 옵션에 ADXLibrary 밑의 Frameworks 중, FBAudienceNetwork.framework을 제외한 나머지 라이브러리들을 추가합니다.

## 3) Rewarded Video 연동 선택
MoPub/AdMob 연동 코드를 함께 사용하시면 정상적으로 delegate method 호출이 되지 않을 수 있으므로, 반드시 하나의 연동 코드만 사용해주셔야 합니다.

## 4) Add test device
**AdMob Rewarded Video를 사용하신다면 개발중에는 반드시 아래 내용을 따라 테스트 디바이스를 등록하여 진행해주시기 바랍니다.**

AdMob Rewarded Video 코드가 포함된 Application을 실행하면 아래와 같은 로그가 출력됩니다. 

#### - iOS
     <Google> To get test ads on this device, call:
     request.testDevices = @[ "2077ef9a63d2b398840261c8221a0c9b" ];

이 device ID를 복사하여 테스트 디바이스로 등록해주시면 됩니다. 
```Swift
let request = GADRequest()
request.testDevices = ["2077ef9a63d2b398840261c8221a0c9b"]