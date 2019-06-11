# Description

## Controls

**ColoredClickableSpan** - a child of an abstract ClickableSpan that allows to make a part of text clickable with a specified action and removes standard underline decoration.

_colorResourceId_ is screen background color

Text color is the theme's _accent color_ or _android:textColorLink_ if this attribute is defined in the theme.

For the TextView in which you want to set text with this Span you should also set __textView.MovementMethod = LinkMovementMethod.Instance;_

**NonConsumingTouchesToolbar** - a Toolbar that passes touches to the views below (default Toolbar consumes all touches itself)

**SwipeControlViewPager** - a ViewPager that supports disabling swipe navigation between pages