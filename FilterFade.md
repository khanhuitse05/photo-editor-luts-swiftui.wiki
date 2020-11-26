# FilterFade

``` swift
public struct FilterFade: Filtering, Equatable, Codable
```

## Inheritance

`Codable`, `Equatable`, [`Filtering`](./Filtering)

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `intensity`

``` swift
var intensity: Double = 0
```

## Methods

### `apply(to:sourceImage:)`

``` swift
public func apply(to image: CIImage, sourceImage: CIImage) -> CIImage
```
