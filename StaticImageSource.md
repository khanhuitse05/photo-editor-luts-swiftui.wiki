# StaticImageSource

``` swift
public struct StaticImageSource: ImageSourceType
```

## Inheritance

[`ImageSourceType`](./ImageSourceType)

## Initializers

### `init(source:)`

<dl>
<dt><code>os(iOS)</code></dt>
<dd>

``` swift
public init(source: UIImage)
```

</dd>
</dl>

### `init(source:)`

``` swift
public init(source: CIImage)
```

## Properties

### `imageSource`

``` swift
var imageSource: ImageSource?
```

## Methods

### `setImageUpdateListener(_:)`

``` swift
public func setImageUpdateListener(_ listner: @escaping (ImageSourceType) -> Void)
```
