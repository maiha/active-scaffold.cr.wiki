Available parameters are in
- [ActiveScaffold::Default](https://github.com/maiha/active-scaffold.cr/blob/master/src/active_scaffold/default.cr)

You can set global settings by overwriting codes in initial stages such as
- `config/initializers/active_scaffold.cr`

## examples
hide timestamps in list
```crystal
module ActiveScaffold::Default::List
  COLUMNS_DEL.replace %w( created_at updated_at )
end
```
