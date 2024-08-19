[[◀ Apple Developer Account|Apple-Developer-Account]]

# Appstore Connect
* [appstoreconnect](https://appstoreconnect.apple.com/login)
* 기타 설명
    * [블로그 설명 링크](https://velog.io/@minji0801/앱스토어에-앱-등록하는-방법을-모르겠다)
    * [블로그 설명 링크](https://velog.io/@darak551/IOS-배포-배포단계)
    * [블로그 설명 링크](https://ohwhatisthis.tistory.com/32)
    * [블로그 설명 링크](https://singularis7.tistory.com/122)

* `https://sonkoni.github.io` ~ `https://USER_NAME.github.io`

# Trouble Shooting
## `CFBundleExecutable` 문제
* `CFBundleExecutable` 삭제
* `CFBundlePackageType` `BNDL`(Strig)
```
Unexpected CFBundleExecutable Key. The bundle at 'Payload/MiniTimer.app/IosRes.bundle' does not contain a bundle executable. If this bundle intentionally does not contain an executable, consider removing the CFBundleExecutable key from its Info.plist and using a CFBundlePackageType of BNDL. If this bundle is part of a third-party framework, consider contacting the developer of the framework for an update to address this issue. (ID: 7c67d9e9-3b10-447d-8d9c-16f342265398)
```
<p align="left"><img src="./images/20240819a2.jpg" width="300"></p>
