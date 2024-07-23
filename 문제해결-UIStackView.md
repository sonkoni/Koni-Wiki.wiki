
# 마진 넣기
## ...
```objective-c
stackView.layoutMargins = UIEdgeInsetsMake(10.0, 10.0, 10.0, 10.0); // <- UIView 의 property이다.
stackView.layoutMarginsRelativeArrangement = YES;
```

```swift
stackView.layoutMargins = UIEdgeInsets(top: 15.0, left: 16.0, bottom: 0.0, right: 16.0)
stackView.isLayoutMarginsRelativeArrangement = true
```