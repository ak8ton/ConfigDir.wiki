## `ConfigEventArgs`

Config event options
```csharp
public class ConfigDir.Data.ConfigEventArgs

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Type` | ExpectedType | Expected type of value | 
| `String` | Path | Path of value | 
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
| `String` | Description | Finder description | 
| `String` | Key | Key of Finder in parent Finder | 
| `IEnumerable<String>` | Keys | List of existing keys | 
| `Finder` | Parent | Farent Finder | 


Events

| Type | Name | Summary | 
| --- | --- | --- | 
| `ValidateEventHandler` | OnValidate | Validate value event | 
| `ConfigEventHandler` | OnValueFound | Value found error event | 
| `ConfigEventHandler` | OnValueNotFound | Value not found error event | 
| `ConfigEventHandler` | OnValueTypeError | Value type casting error event | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `Finder` | Extend(`ISource` source) | Add new values only | 
| `TValue` | GetValue(`String` key) | Get value by key and type | 
| `Type` | GetValueType(`String` key) |  | 
| `void` | SetValue(`String` key, `Object` value) | Set value of key | 
| `Finder` | Update(`ISource` source) | Add new and override existing values | 


