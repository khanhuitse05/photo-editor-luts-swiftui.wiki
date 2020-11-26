# FilterVignette

``` swift
public struct FilterVignette: Filtering, Equatable, Codable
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
let range: ParameterRange<Double, FilterVignette>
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
