# FilterWhiteBalance

``` swift
public struct FilterWhiteBalance: Filtering, Equatable, Codable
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
let range: ParameterRange<Double, FilterTemperature>
```

### `valueTemperature`

``` swift
var valueTemperature: Double = 0
```

### `valueTint`

``` swift
var valueTint: Double = 0
```

## Methods

### `apply(to:sourceImage:)`

``` swift
public func apply(to image: CIImage, sourceImage: CIImage) -> CIImage
```
