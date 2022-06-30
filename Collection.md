# Collection

``` swift
public class Collection 
```

## Initializers

### `init(name:identifier:cubeInfos:)`

``` swift
public init(
        name: String,
        identifier: String,
        cubeInfos: [FilterColorCubeInfo] = []
    ) 
```

## Properties

### `name`

``` swift
public let name: String
```

### `identifier`

``` swift
public let identifier: String
```

### `cubeInfos`

``` swift
public var cubeInfos:[FilterColorCubeInfo]
```

### `cubePreviews`

``` swift
public var cubePreviews:[PreviewFilterColorCube] = []
```

## Methods

### `setImage(image:)`

``` swift
public func setImage(image:CIImage?)
```

### `reset()`

``` swift
public func reset()
```
