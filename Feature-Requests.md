### Work in Progress (Don't modify this section)

* Unit tests (validating the view frames are set correctly)

### Feature Requests (Feel free to add to this list)

**It's helpful if you sign your request with your GitHub username, e.g. `--username`**

* Add support for new iOS 8 API (last baseline attribute, etc). -- smileyborg
* Print the added constraint in a human readable mode or in visual format language ([documentation here](https://developer.apple.com/library/mac/documentation/UserExperience/Conceptual/AutolayoutPG/Articles/formatLanguage.html#//apple_ref/doc/uid/TP40010853-CH3-SW1)). Guy you rock, you saved my life --gali8
    * iOS 8 is exposing an existing private API -[NSLayoutConstraint identifier] which was introduced with iOS 7, which could potentially be used for this purpose. I need to investigate how this is used and explore setting it automatically when the API is called. --smileyborg