# FilterColorCube

A Filter using LUT Image (backed by CIColorCubeWithColorSpace)
About LUT Image -\> https:​//en.wikipedia.org/wiki/Lookup\_table

``` swift
public struct FilterColorCube: Filtering, Equatable
```

## Inheritance

`Equatable`, [`Filtering`](./Filtering)

## Initializers

### `init(name:identifier:lutImage:dimension:amount:colorSpace:)`

``` swift
public init(name: String, identifier: String, lutImage: Image, dimension: Int, amount: Double = 1, colorSpace: CGColorSpace = CGColorSpace.init(name: CGColorSpace.sRGB) ?? CGColorSpaceCreateDeviceRGB())
```

### `init(name:identifier:filter:amount:)`

``` swift
public init(name: String, identifier: String, filter: CIFilter, amount: Double = 1)
```

## Properties

### `range`

``` swift
let range: ParameterRange<Double, FilterColorCube>
```

### `filter`

``` swift
let filter: CIFilter
```

### `name`

``` swift
let name: String
```

### `identifier`

``` swift
let identifier: String
```

### `amount`

``` swift
var amount: Double = 1
```

## Methods

### `apply(to:sourceImage:)`

``` swift
public func apply(to image: CIImage, sourceImage: CIImage) -> CIImage
```
