How to create custom view via VS for Mac:

### Approach 1

- Create Table/CollectionViewCell
- Change base class to the `CustomViewBase`
- Remove `..Cell.xib`
- Create new view (xib) with the same name (use freeform size)
- Attach new xib to the custom view (as File's Owner Class)

### Approach 2

- Create new view (xib) (use freeform size)
- Create empty class with attribute `[Register("MyCusomView")]`
- Change base class to the `CustomViewBase`
- Restart XCode if open
- Attach new xib to the custom view (as File's Owner Class)