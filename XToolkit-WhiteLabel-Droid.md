[< XToolkit.WhiteLabel](XToolkit-WhiteLabel)

# Description

## Controls

### ColoredClickableSpan

A child of an abstract ClickableSpan that allows to make a part of text clickable with a specified action and removes standard underline decoration.

`colorResourceId` is screen background color

Text color is the theme's _accent color_ or `android:textColorLink` if this attribute is defined in the theme.

For the TextView in which you want to set text with this Span you should also set
```
textView.MovementMethod = LinkMovementMethod.Instance;
```

### NonConsumingTouchesToolbar

A Toolbar that passes touches to the views below (default Toolbar consumes all touches itself)

### SwipeControlViewPager

A ViewPager that supports disabling swipe navigation between pages