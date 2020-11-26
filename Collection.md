# Collection

``` swift
public class Collection
```

## Initializers

### `init(name:identifier:cubeInfos:)`

``` swift
public init(name: String, identifier: String, cubeInfos: [FilterColorCubeInfo] = [])
```

## Properties

### `name`

``` swift
let name: String
```

### `identifier`

``` swift
let identifier: String
```

### `cubeInfos`

``` swift
var cubeInfos: [FilterColorCubeInfo]
```

### `cubePreviews`

``` swift
var cubePreviews: [PreviewFilterColorCube] = []
```

## Methods

### `setImage(image:)`

``` swift
public func setImage(image: CIImage?)
```

### `reset()`

``` swift
public func reset()
```
