
## iOS

All `Binbable*` sources work with reusable cells, for that must be declared before use:

- Registration cell as reusable:
`Table\CollectionView.RegisterNibForCellReuse(ItemViewCell.Nib, ItemViewCell.Key);`
- Inherit `BindableTableViewCell`, `BindableCollectionViewCell`, `BindableTableViewHeaderFooterView`, `BindableUICollectionReusableView` or any custom cell with `IBindableView` interface.

More samples about using those sources you can see in our [Playground](https://github.com/Softeq/XToolkit.WhiteLabel/tree/master/samples/Playground/Playground.iOS/ViewControllers/Collections).

### UITableViewSource

#### BindableTableViewSource<TItem, TItemCell>

```cs
var source = new BindableTableViewSource<ItemViewModel, ItemViewCell>(ViewModel.Items);
```

#### BindableGroupTableViewSource<TKey, TItem, TGroupCell, TItemCell>

```cs
var source = new BindableGroupTableViewSource<HeaderViewModel, ItemViewModel, HeaderViewCell, ItemViewCell>(TableView, ViewModel.Items);
```

### UICollectionViewSource

#### BindableCollectionViewSource<TItem, TCell>

```cs
var source = new BindableCollectionViewSource<ItemViewModel, ItemViewCell>(ViewModel.Items);
```

#### BindableGroupCollectionViewSource<TKey, TItem, THeaderView, TItemCell>

```cs
var source = new BindableGroupCollectionViewSource<HeaderViewModel, ItemViewModel, HeaderViewCell, ItemViewCell>(ViewModel.Items);
```

## Android

All `Binbable*` adapters work with reusable ViewHolders, for that must be declared before use:

- Inherit `BindableViewHolder`, or any custom ViewHolder with `IBindableViewHolder` interface.
- Add `BindableViewHolderLayout` attribute for auto-inflating ViewHolder layout. 

More samples about using those sources you can see in our [Playground](https://github.com/Softeq/XToolkit.WhiteLabel/tree/master/samples/Playground/Playground.Droid/Views/Collections).

#### BindableRecyclerViewAdapter<TViewModel, TViewHolder>

```cs
var adapter = new BindableRecyclerViewAdapter<ItemViewModel, ItemViewHolder>(ViewModel.Items);
```

#### BindableGroupRecyclerViewAdapter<TKey, TItem, TItemHolder>

```cs
var adapter = new BindableGroupRecyclerViewAdapter<HeaderViewModel, ItemViewModel, ItemViewHolder>(ViewModel.Items)
{
    HeaderSectionViewHolder = typeof(HeaderViewHolder)
};
```
