# PureLayout v3.0.0
PureLayout v3.0.0 is a major release, with new APIs, enhancements, and other changes. See the [release notes](https://github.com/smileyborg/PureLayout/releases/tag/v3.0.0) for an overview of changes.

## Moved APIs
The most significant breaking change in PureLayout v3.0.0 is the move of the following class methods from their original home on `UIView`/`NSView` to their new home on `NSLayoutConstraint`:
* `+[autoCreateConstraintsWithoutInstalling:]`
* `+[autoSetPriority:forConstraints:]`
* `+[autoSetIdentifier:forConstraints:]`

When migrating existing code using v2.x to v3.0.0, you just need to change the class name at each call site. For example, this code using PureLayout v2.x:
```objc
[UIView autoSetPriority:UILayoutPriorityDefaultHigh forConstraints:^{ /* ... */ }];
```

Simply changes to the following with PureLayout v3.0.0:
```objc
[NSLayoutConstraint autoSetPriority:UILayoutPriorityDefaultHigh forConstraints:^{ /* ... */ }];
```

### Easily Convert using Find & Replace
![](https://github.com/smileyborg/PureLayout/blob/master/Images/XcodeRegexFindReplaceScreenshot.png)
You can use a global find & replace in Xcode with the following regular expression patterns to quickly make this change.

#### Objective-C
**Find** Regex Pattern:
```
(\[\s*)(UIView|NSView|ALView)(\s+(autoCreateConstraintsWithoutInstalling|autoSetPriority|autoSetIdentifier):)
```
**Replace** Regex Pattern:
```
$1NSLayoutConstraint$3
```

#### Swift
**Find** Regex Pattern:
```
(UIView|NSView|ALView)(\w*\.\w*(autoCreateConstraintsWithoutInstalling|autoSetPriority|autoSetIdentifier)\w*\()
```
**Replace** Regex Pattern:
```
NSLayoutConstraint$2
```

## Removed APIs
The APIs that were deprecated in PureLayout v2.0.0 have been removed entirely. You weren't using those anymore, right? :wink: See this section of the [v2.x Migration Guide](https://github.com/smileyborg/PureLayout/wiki/Migrating-from-PureLayout-v1.x-to-v2.0#deprecated-apis) for more details.