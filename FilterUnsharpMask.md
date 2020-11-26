# FilterUnsharpMask

``` swift
public struct FilterUnsharpMask: Filtering, Equatable, Codable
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

### `radius`

``` swift
var radius: Double = 0
```

## Methods

### `apply(to:sourceImage:)`

``` swift
public func apply(to image: CIImage, sourceImage: CIImage) -> CIImage
```
