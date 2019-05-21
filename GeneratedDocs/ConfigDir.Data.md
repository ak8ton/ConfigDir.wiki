## `ConfigErrorEventArgs`

Error details
```csharp
public class ConfigDir.Data.ConfigErrorEventArgs

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `ConfigException` | Exception | Exception | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() | String representation | 


## `ConfigEventArgs`

Config event options
```csharp
public class ConfigDir.Data.ConfigEventArgs

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Finder` | Finder | Finder object | 
| `String` | Key | Key | 
| `String` | Path | Path | 
| `Object` | RawValue | Raw value | 
| `ISource` | Source | Source of value | 
| `Object` | Value | Typed value | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() | Get string representation of ConfigEventArgs | 


## `Finder`

Config values finder
```csharp
public class ConfigDir.Data.Finder

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Type` | ConfigType | Config type | 
| `String` | Key | Key of Finder in parent Finder | 
| `IEnumerable<String>` | Keys | List of existing keys | 
| `Finder` | Parent | Farent Finder | 


Events

| Type | Name | Summary | 
| --- | --- | --- | 
| `ConfigErrorEventHandler` | OnConfigError | Any config error event | 
| `ConfigEventHandler` | OnValueFound | Value found error event | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Finder` | Extend(`ISource` source) | Add new values only | 
| `TValue` | GetValue(`String` key) | Get value by key and type | 
| `void` | SetValue(`String` key, `Object` value) | Set value of key | 
| `Finder` | Update(`ISource` source) | Add new and override existing values | 


