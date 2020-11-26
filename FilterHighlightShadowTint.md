# FilterHighlightShadowTint

``` swift
public struct FilterHighlightShadowTint: Filtering, Equatable
```

## Inheritance

`Equatable`, [`Filtering`](./Filtering)

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `highlightColor`

``` swift
var highlightColor: CIColor
```

### `shadowColor`

``` swift
var shadowColor: CIColor
```

## Methods

### `apply(to:sourceImage:)`

``` swift
public func apply(to image: CIImage, sourceImage: CIImage) -> CIImage
```
