[[◀ Apple Developer Account|Apple-Developer-Account]]
# Version 설정
* `TARGETS` -> `Build Settings` -> `Marketing Version`
* `TARGETS` -> `Build Settings` -> `Current Project Version` ~ 이건 자동으로 카운트 올리는 것을 설정하면 좋을듯
<p align="left"><img src="./images/20240819a1.jpg" width="300"></p>

# Archive
* [appstoreconnect](https://appstoreconnect.apple.com/login) 에 빌드버전을 올리기 위해서는 다음과 같이해야한다.


## Trouble Shooting
### `CFBundleExecutable` 문제
* `CFBundleExecutable` 삭제
* `CFBundlePackageType` `BNDL`(Strig)
```
Unexpected CFBundleExecutable Key. The bundle at 'Payload/MiniTimer.app/IosRes.bundle' does not contain a bundle executable. If this bundle intentionally does not contain an executable, consider removing the CFBundleExecutable key from its Info.plist and using a CFBundlePackageType of BNDL. If this bundle is part of a third-party framework, consider contacting the developer of the framework for an update to address this issue. (ID: 7c67d9e9-3b10-447d-8d9c-16f342265398)
```
<p align="left"><img src="./images/20240819a2.jpg" width="300"></p>
