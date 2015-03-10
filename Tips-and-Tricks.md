### Getting started with PureLayout

If you haven't checked it out already, start with the demos in the [Xcode project](https://github.com/smileyborg/PureLayout/tree/master/PureLayout) in this repository. The examples for iOS and OS X covers all sorts of scenarios, from beginning to advanced usage of PureLayout and Auto Layout in general. Even if you feel comfortable with PureLayout, you'll probably learn something new by looking through these demos. Be sure to read through the comments and code in the [.m file for each demo](https://github.com/smileyborg/PureLayout/tree/master/PureLayout/Example-iOS/Demos) as you run the project, and play with the existing code to try new things and make sure you understand what's going on.

### Where to add constraints in code

If you're adding constraints from within a UIView subclass, you should override the `-[UIView updateConstraints]` method. If you're adding constraints from within a UIViewController subclass, you override the `-[UIViewController updateViewConstraints]` method. You must call `super` from both, and you should call `super` **at the very end** of your implementation. (You may get a runtime crash if you call `super` before you change constraints on the view.)

Note that both updateConstraints methods may be called more than once during the lifetime of the object (and frequently are called many times), so you need to avoid creating & adding duplicate constraints -- duplicate constraints will degrade performance and potentially cause other issues. You should keep a BOOL flag that lets you know once you have done your initial constraint setup. Here's an example of a typical implementation:

    // In the class header or class extension:
    @property (nonatomic, assign) BOOL didSetupConstraints;
    
    // ...

    // In the class implementation:
    - (void)updateConstraints {
        if (!self.didSetupConstraints) {
            // Do your initial constraint setup
            // ...
            self.didSetupConstraints = YES;
        }
        [super updateConstraints];
    }

### Using PureLayout together with Interface Builder constraints

You may want to use a combination of an Interface Builder file (nib/xib/storyboard) that specifies some constraints along with additional constraints added in code using the PureLayout API. In general, this is a fine way of doing things.

Be aware that when using Xcode 5, you are allowed to have ambiguous layouts in Interface Builder, and at build time (without telling you) Xcode will automatically create and add in the necessary constraints to make your layout fully specified. This can cause problems for you at runtime if these auto-generated IB constraints end up conflicting with constraints you create and add in code.

To solve this issue, you'll need to create placeholder constraints for any ambiguous parts of your layout in Interface Builder. These placeholder constraints are removed from your layout at build time, and also prevent the auto-generated IB constraints from being added in their place. See [this Stack Overflow answer](http://stackoverflow.com/a/19020006/796419) for more info.

### Debugging constraint issues

If you're having an issue with a constraint being broken due to a conflict (check your console output), one of the best ways to debug is to comment out constraints one-by-one in reverse order until the issue disappears. (Alternatively, you can comment all the constraints out and add them back in one-by-one until the issue appears.) This will help you isolate the particular constraint(s) that are causing the problem.

Don't forget to use the `identifier` property of constraints to set a human-readable description string. This can help greatly when you have a bunch of constraints in conflict, and you can quickly figure out which ones are which. See the [iOS Demo 8](https://github.com/smileyborg/PureLayout/blob/master/PureLayout/Example-iOS/Demos/ALiOSDemo8ViewController.m#L44) in the PureLayout Example project to see how these work.

### Using Auto Layout in table views

Using Auto Layout within a UITableViewCell can be very powerful, but also very tricky to get right (and not have atrocious performance). I've written a [nice post about this](http://stackoverflow.com/questions/18746929/using-auto-layout-in-uitableview-for-dynamic-cell-layouts-variable-row-heights) over at Stack Overflow which includes a high-level overview of the approach and some tips to get you started.

### Learning more about Auto Layout

Check out the awesome *[Advanced Auto Layout Toolbox](http://www.objc.io/issue-3/advanced-auto-layout-toolbox.html)* article over at [objc.io](http://www.objc.io) by Florian Kugler. I promise it's worth the read.