Available parameters are in
- [ActiveScaffold::Default](https://github.com/maiha/active-scaffold.cr/blob/master/src/active_scaffold/default.cr)

You can set global settings by overwriting codes in initial stages such as
- `config/initializers/active_scaffold.cr`

## Examples
#### config: permit only list actions
```crystal
module ActiveScaffold::Default::Global
  ACTIONS.replace %w( list )
end
```

#### config.list: pagination size
```crystal
module ActiveScaffold::Default::List
  PAGING = {limit: 5}
end
```

#### config.list: hide timestamps
```crystal
module ActiveScaffold::Default::List
  COLUMNS_DEL.replace %w( created_at updated_at )
end
```
