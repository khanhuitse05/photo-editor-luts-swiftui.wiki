# FilterColor

``` swift
public struct FilterColor: Filtering, Equatable, Codable
```

## Inheritance

`Codable`, `Equatable`, [`Filtering`](./Filtering)

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `rangeSaturation`

``` swift
let rangeSaturation: ParameterRange<Double, FilterContrast>
```

### `rangeBrightness`

``` swift
let rangeBrightness: ParameterRange<Double, FilterContrast>
```

### `rangeContrast`

``` swift
let rangeContrast: ParameterRange<Double, FilterContrast>
```

### `valueSaturation`

``` swift
var valueSaturation: Double = 1
```

### `valueBrightness`

``` swift
var valueBrightness: Double = 0
```

### `valueContrast`

``` swift
var valueContrast: Double = 1
```

## Methods

### `apply(to:sourceImage:)`

``` swift
public func apply(to image: CIImage, sourceImage: CIImage) -> CIImage
```
