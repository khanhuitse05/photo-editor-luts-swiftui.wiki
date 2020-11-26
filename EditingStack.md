# EditingStack

``` swift
open class EditingStack
```

## Initializers

### `init(source:previewSize:screenScale:)`

``` swift
public init(source: ImageSourceType, previewSize: CGSize, screenScale: CGFloat = UIScreen.main.scale)
```

## Properties

### `source`

``` swift
let source: ImageSourceType
```

### `delegate`

``` swift
var delegate: EditingStackDelegate?
```

### `preferredPreviewSize`

``` swift
let preferredPreviewSize: CGSize
```

### `targetScreenScale`

``` swift
let targetScreenScale: CGFloat
```

### `previewImage`

``` swift
var previewImage: CIImage?
```

### `originalPreviewImage`

``` swift
var originalPreviewImage: CIImage?
```

### `adjustmentImage`

``` swift
var adjustmentImage: CIImage?
```

### `aspectRatio`

``` swift
var aspectRatio: CGSize?
```

### `isDirty`

``` swift
var isDirty: Bool
```

### `canUndo`

``` swift
var canUndo: Bool
```

### `draftEdit`

``` swift
var draftEdit: Edit?
```

### `currentEdit`

``` swift
var currentEdit: Edit
```

### `edits`

``` swift
var edits: [Edit]
```

## Methods

### `initialCrop()`

``` swift
open func initialCrop()
```

### `requestApplyingFilterImage()`

``` swift
public func requestApplyingFilterImage() -> CIImage
```

### `commit()`

``` swift
public func commit()
```

### `revert()`

``` swift
public func revert()
```

### `undo()`

``` swift
public func undo()
```

### `removeAllHistory()`

``` swift
public func removeAllHistory()
```

### `set(filters:)`

``` swift
public func set(filters: (inout Edit.Filters) -> Void)
```

### `setAdjustment(cropRect:)`

``` swift
public func setAdjustment(cropRect: CGRect)
```

### `set(blurringMaskPaths:)`

``` swift
public func set(blurringMaskPaths: [DrawnPathInRect])
```

### `makeRenderer()`

``` swift
public func makeRenderer() -> ImageRenderer
```
