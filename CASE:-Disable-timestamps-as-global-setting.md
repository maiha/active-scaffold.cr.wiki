You can set global settings by overwriting codes in initial stages such as
- `config/initializers/active_scaffold.cr`

## negative macro
```crystal
class ActiveScaffold::Data::Columns(T)
  negative %w( created_at created_by updated_at updated_by deleted_at deleted_by )
end
```

This generates code like this.

```crystal
class ActiveScaffold::Data::Columns(T)
  property negative = build_negative

  def build_negative
    Set.new(%w( created_at created_by updated_at updated_by deleted_at deleted_by ))
  end
end
```
