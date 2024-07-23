
# Auto Shrink
- 대신 스타일(xib)이 default여야한다.
```objective-c
button.titleLabel.adjustsFontSizeToFitWidth = YES;
button.titleLabel.minimumScaleFactor = 0.5;
```

# 타이틀 - 자연스러운 변화
- 셀렉션, 언셀렉션 토글 시에 타이틀이 터치다운에서 미리 변화해버려서 혼란스운 일을 방지한다.
- 문자열 & 색
```objective-c
[button setTitle:@"섹션편집" forState:UIControlStateNormal];
[button setTitle:@"Done" forState:UIControlStateSelected];
[button setTitle:@"섹션편집" forState:UIControlStateHighlighted];
[button setTitle:@"Done" forState:UIControlStateSelected | UIControlStateHighlighted];
    
[button setTitleColor:[UIColor systemBlueColor] forState:UIControlStateNormal];
[button setTitleColor:[UIColor systemBlueColor] forState:UIControlStateSelected];
[button setTitleColor:[UIColor lightGrayColor] forState:UIControlStateHighlighted];
[button setTitleColor:[UIColor lightGrayColor] forState:UIControlStateSelected | UIControlStateHighlighted];

// disable 대응
[button setTitleColor:[UIColor blackColor] forState:UIControlStateNormal];
[button setTitleColor:[UIColor blackColor] forState:UIControlStateSelected];
[button setTitleColor:[UIColor lightGrayColor] forState:UIControlStateSelected|UIControlStateDisabled];
[button setTitleColor:[UIColor lightGrayColor] forState:UIControlStateDisabled];
```

# Alignment
- XIB에서 관찰할 수 있다. **Control** 섹션

```objective-c
button.contentHorizontalAlignment = UIControlContentHorizontalAlignmentLeading; // UIControl에 존재함
```

# 이미지 하이라이트 막기
- 타입 커스텀인 듯.
- 대신 스타일(xib)이 default여야한다. // 아니어도 되는 듯?

```objective-c
[button setImage:selectedImage forState:UIControlStateSelected];
[button setImage:unSelectedImage forState:UIControlStateNormal];
[button setImage:selectedImage forState:UIControlStateSelected | UIControlStateHighlighted];
[button setImage:unSelectedImage forState:UIControlStateHighlighted];
```

- 모달이 뜰때에 하이라이트 막으려면

```objective-c
button.tintAdjustmentMode = UIViewTintAdjustmentModeNormal;
```

# Note
- [tintAdjustmentMode](http://192.241.200.240/index.php?title=Api:UIKit/UIView/tintAdjustmentMode)