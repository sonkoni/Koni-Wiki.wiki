# [개발자 계정](https://developer.apple.com/account)
* `isomorphic111@gmail.com`
    * 개인용으로 등록했다. 
    * 129,000원/1년, KG 이니시스, email 영수증 보관
    * 2024년 8월 13일 개인으로 재등록
* 등록방법 및 절차
    * [링크](https://documentation.swing2app.co.kr/knowledgebase/appstore/apple-developer) ~ Web
    * [링크](https://drive.google.com/file/d/131HZDFQZAACpCr2XDZSntHZCsQHjfKTY/view?usp=share_link) ~ Google Drive
    * [링크](https://drive.google.com/file/d/1dZ1OU1r_ImD33R86qU0YbrKUOFS9bl1n/view?usp=share_link) ~ Google Drive

## [기기 등록하기](https://developer.apple.com/kr/help/account/register-devices/devices-overview)
* [Certificates, Identifiers & Profiles](https://developer.apple.com/account/resources/devices/list)
* [블로그 설명 링크](https://velog.io/@darak551/IOS팀원-Device기기-등록)
* [링크](https://drive.google.com/file/d/1lJMJf2ig0pthb4CmX-I1JoZrWPQUumxh/view?usp=share_link) ~ Google Drive


## App 배포하기
- [[appstoreconnect|Apple-Developer-Account-App배포하기-appstoreconnect]]
    - [문제발생 시 어필하기](https://developer.apple.com/contact/topic/select)

- [[XCode설정 및 아카이브|Apple-Developer-Account-App배포하기-XCode설정]]
    - 아카이브
    - 버전: `TARGETS` -> `Build Settings` -> `Marketing Version`
    - 앱이름, 짧은앱 이름, 릴리즈 버전, 빌드 버전, 카피라이트(©2016, My Company. 식으로.)

## iCloud Sync 테스트
* [기본설명](https://drive.google.com/file/d/1regrYyXb2YeWVcxhBP6MVR9uZIGvDYKO/view?usp=share_link)
* [애플](https://developer.apple.com/kr/icloud/cloudkit/)
    1. [identifiers 등록](https://developer.apple.com/account/resources/identifiers/list) ~ 앱의 번들 ID를 등록하고 iCloudKit을 사용하겠다고 설정함
    2. [CloudKit Console](https://icloud.developer.apple.com/dashboard/home/teams/YVU8F987KJ) ~ 싱크될 데이터의 설정
    3. [cloudkit-coredatasync 샘플](https://github.com/apple/sample-cloudkit-coredatasync)
* [블로그 설명 링크](https://nsios.tistory.com/176)
* [블로그 설명 링크](https://nsios.tistory.com/177)
* 기타 블로그 설명
    * [링크](https://velog.io/@maddie/iOS-CloudKit)
    * [링크](https://ios-development.tistory.com/813)
    * [링크](https://inuplace.tistory.com/1402)
    * [링크](https://github.com/AbhiMakadia/CoreDataICloudSync/tree/main?tab=readme-ov-file)

### 정리목록
* Templer -> 아이클라우드+코어데이터_중요 -> iColud_Samples
    * CoreData iCloud - CloudTester (README 중요)
    * CoreDataToDo_길호다듬_굿 -> CoreToDo_objc (쉬운 예) - 스위프트 버전에는 버그가 있는 것으로 사료된다. 싱크가 잘안된다.


### Trouble Shooting
* internal Error 발생 시, 재로그인
* [Field 'recordName' is not marked queryable](https://stackoverflow.com/questions/69610184/field-recordname-is-not-marked-queryable-cloudkit-dashboard) ~ Indexes에서 `recordName`을 queryable 하게 만들어라
* XCode에서 컴파일한 후 Stop하고 싱크 테스트하면된다. 그렇지 않으면 XCode와 연결된 기기는 일방향 싱크만된다.