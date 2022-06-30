# PECtlAction

``` swift
public enum PECtlAction 
```

## Enumeration Cases

### `setFilter`

``` swift
case setFilter((inout EditingStack.Edit.Filters) -> Void)
```

### `applyFilter`

``` swift
case applyFilter((inout EditingStack.Edit.Filters) -> Void)
```

### `commit`

``` swift
case commit
```

### `revert`

``` swift
case revert
```

### `undo`

``` swift
case undo
```

### `applyRecipe`

``` swift
case applyRecipe(RecipeObject)
```
