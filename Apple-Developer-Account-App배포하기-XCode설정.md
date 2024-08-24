[[◀ Apple Developer Account|Apple-Developer-Account]]
# Version 설정
* `TARGETS` -> `Build Settings` -> `Marketing Version`
* `TARGETS` -> `Build Settings` -> `Current Project Version` ~ 이건 자동으로 카운트 올리는 것을 설정하면 좋을듯
<p align="left"><img src="./images/20240819a1.jpg" width="300"></p>

<table>
<thead>
<tr>
<th>Key</th>
<th>Raw Key</th>
</tr>
</thead>
<tbody>
<tr>
<td>
<pre><code>Bundle name
</code></pre>
</td>
<td>
<pre><code>CFBundleName
</code></pre>
</td>
</tr>
<tr>
<td>
<pre><code>Bundle identifier
</code></pre>
</td>
<td>
<pre><code>CFBundleldentifier
</code></pre>
</td>
</tr>
<tr>
<td>
<pre><code>Bundle version string (short)
</code></pre>
</td>
<td>
<pre><code>CFBundleShortVersionString
</code></pre>
</td>
</tr>
</tbody>
</table>


| Task           | Time required | Assigned to   | Current Status | Finished | 
|----------------|---------------|---------------|----------------|-----------|
| Calendar Cache | > 5 hours  | - | in progress | - [x] ok?
| Object Cache   | > 5 hours  | - | in progress | [x] item1<br/>[ ] item2
| Object Cache   | > 5 hours  | - | in progress | <ul><li>- [x] item1</li><li>- [ ] item2</li></ul>
| Object Cache   | > 5 hours  | - | in progress | <ul><li>[x] item1</li><li>[ ] item2</li></ul>

# 빌드 업로드하기
* [appstoreconnect](https://appstoreconnect.apple.com/login) 에 빌드버전을 올리기 위해서는 다음과 같이해야한다.
* 우선 **Xcode**에서 해당 프로젝트를 열고, **[Product → Archive]** 메뉴를 선택한다. 이때, 빌드 대상을 시뮬레이터로 선택하면 Archive 메뉴가 비활성화되기 때문에 **반드시 실기기를 빌드 대상으로** 둔다. 그럼 아래 창이 나타날 것이다. 버전과 빌드 번호를 확인하고 **Distribute App**을 클릭한다.
<p align="left"><img src="./images/20240823a1.jpg" width="300"></p>

## Trouble Shooting
### `CFBundleExecutable` 문제
* `CFBundleExecutable` 삭제
* `CFBundlePackageType` `BNDL`(Strig)
```
Unexpected CFBundleExecutable Key. The bundle at 'Payload/MiniTimer.app/IosRes.bundle' does not contain a bundle executable. If this bundle intentionally does not contain an executable, consider removing the CFBundleExecutable key from its Info.plist and using a CFBundlePackageType of BNDL. If this bundle is part of a third-party framework, consider contacting the developer of the framework for an update to address this issue. (ID: 7c67d9e9-3b10-447d-8d9c-16f342265398)
```
<p align="left"><img src="./images/20240819a2.jpg" width="300"></p>
