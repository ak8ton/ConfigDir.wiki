## `Config`

Binding base class
```csharp
public abstract class ConfigDir.Config
    : IConfig

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Finder` | Finder | Finder object | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `void` | Validate(`String` key, `Object` value) | Custom validation | 


Static Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | BasePath | Default base path of config directory | 


Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `TConfig` | GetOrCreate(`String` path) | Bind directory to configuration object | 
| `TConfig` | GetOrCreate(`String` path, `Action<TConfig>` init) | Bind directory to configuration object | 
| `void` | ResetAll() | Clear main cache | 


## `Extensions`

Finder extensions methods
```csharp
public static class ConfigDir.Extensions

```

Static Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | GetPath(this `Finder` config, `String` lastKay) | Get path string | 
| `String` | GetSummary(this `Finder` finder, `String` key) | Summary of value by key | 
| `Type` | GetValueType(this `Finder` finder, `String` key) | Type of value by key | 


## `IArray`

Source value type for array representation
```csharp
public interface ConfigDir.IArray
    : IEnumerable<Object>, IEnumerable

```

## `IConfig`

Configuration base interface
```csharp
public interface ConfigDir.IConfig

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Finder` | Finder | Finder object | 


## `ISource`

Configuration source base interface
```csharp
public interface ConfigDir.ISource

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `IEnumerable<Object>` | GetAllValues(`String` key) | Get all values by key | 
| `String` | ToString() | String representation | 


## `SummaryAttribute`

Configuration property description
```csharp
public class ConfigDir.SummaryAttribute
    : Attribute, _Attribute

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | Summary | Summary | 


