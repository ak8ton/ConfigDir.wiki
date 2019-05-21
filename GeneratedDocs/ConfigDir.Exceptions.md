## `ConfigException`

Base Config error exception class
```csharp
public class ConfigDir.Exceptions.ConfigException
    : Exception, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | RequestedPath | Requested path | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() | String representation | 


## `FileException`

Any file IO errors
```csharp
public class ConfigDir.Exceptions.FileException
    : ConfigException, ISerializable, _Exception

```

## `ValueIsNullException`

Config value not found
```csharp
public class ConfigDir.Exceptions.ValueIsNullException
    : ConfigException, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ErrorPath | Path where error occurred | 
| `ISource` | ErrorSource | Source where error occurred | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() | String representation | 


## `ValueNotFoundException`

Config value not found
```csharp
public class ConfigDir.Exceptions.ValueNotFoundException
    : ConfigException, ISerializable, _Exception

```

Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() | String representation | 


## `ValueTypeException`

Represents errors that occur when config option has incorrect value
```csharp
public class ConfigDir.Exceptions.ValueTypeException
    : ValueIsNullException, ISerializable, _Exception

```

Properties

| Type | Name | Summary | 
| --- | --- | --- | 
| `Object` | ErrorValue | Error value | 
| `Type` | RequiredType | Required value type | 


Methods

| Type | Name | Summary | 
| --- | --- | --- | 
| `String` | ToString() | String representation | 


