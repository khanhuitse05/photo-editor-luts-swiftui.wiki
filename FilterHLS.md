# FilterHLS

``` swift
public struct FilterHLS: Filtering, Equatable
```

## Inheritance

`Equatable`, [`Filtering`](./Filtering)

## Initializers

### `init()`

``` swift
public init()
```

## Properties

### `defaultValue`

``` swift
var defaultValue: [CIVector] = [ CIVector(x: 0, y: 1, z: 1),
                                                  CIVector(x: 0, y: 1, z: 1),
                                                  CIVector(x: 0, y: 1, z: 1),
                                                  CIVector(x: 0, y: 1, z: 1),
                                                  CIVector(x: 0, y: 1, z: 1),
                                                  CIVector(x: 0, y: 1, z: 1),
                                                  CIVector(x: 0, y: 1, z: 1),
                                                  CIVector(x: 0, y: 1, z: 1),]
```

### `inputShift`

``` swift
var inputShift: [CIVector] = FilterHLS.defaultValue
```

## Methods

### `apply(to:sourceImage:)`

``` swift
public func apply(to image: CIImage, sourceImage: CIImage) -> CIImage
```
