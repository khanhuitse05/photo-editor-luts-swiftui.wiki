# FilterContrast

``` swift
public struct FilterContrast: Filtering, Equatable, Codable
```

## Inheritance

`Codable`, `Equatable`, [`Filtering`](./Filtering)

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `range`

``` swift
let range: ParameterRange<Double, FilterContrast>
```

### `value`

``` swift
var value: Double = 0
```

## Methods

### `apply(to:sourceImage:)`

``` swift
public func apply(to image: CIImage, sourceImage: CIImage) -> CIImage
```
