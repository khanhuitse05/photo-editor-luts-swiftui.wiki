# TextAlert

``` swift
public struct TextAlert 
```

## Properties

### `title`

``` swift
public var title: String 
```

### `message`

``` swift
public var message: String 
```

### `placeholder`

``` swift
public var placeholder: String = "" 
```

### `accept`

``` swift
public var accept: String = "OK" 
```

### `cancel`

``` swift
public var cancel: String? = "Cancel" 
```

### `secondaryActionTitle`

``` swift
public var secondaryActionTitle: String? = nil 
```

### `keyboardType`

``` swift
public var keyboardType: UIKeyboardType = .default 
```

### `action`

``` swift
public var action: (String?) -> Void 
```

### `secondaryAction`

``` swift
public var secondaryAction: (() -> Void)? = nil 
```
