# Привязка к типам

Модель данных конфигурации описывается в коде и включает в себя: 
структуру конфига, описание параметров, типизацию значений 
и правила валидации.

Привязка к типам выполняется через описание
интерфейса или абстрактного класса
с нереализованными (abstract) свойствами
доступными для чтения (или чтения и записи)

Привязка к интерфейсу

```c#
  public interface IMyConfig
  {
  	// Только чтение
      int Option1 { get; }
      int Option2 { get; }
      
      // Чтение и запись
      string OptionN { get; set;}
  }
```

Интерфейс можно наследовать от IConfig 
если требуется доступ к объекту Finder
   
```c#
  public interface IMyConfig : ConfigDir.IConfig
  {
      decimal Option { get; }
  }
```

Привязка в абстрактному классу.
Класс должен быть унаследован от Config

```c#
  public abstract class Services : ConfigDir.Config
  {
      public abstract int Service1 { get; }
      public abstract int Service2 { get; }
      public abstract int Service3 { get; }
  }
```

## Поддерживаемые типы значений

Как показано выше привязка выполняется 
к публичным абстрактным свойствам

`T Option { get; }` или `T Option { get; set; }`

**Где T:**

- Вложенный объект конфигурации.Абстрактный класс унаследованный от ConfigDir.Config или интерфейс;
- Любой примитивный тип C# (`int`, `long`, `string` ...);
- Массивы `ConfigDir.IArray<T>`, `IList<T>`, `ICollection<T>` или `IEnumerable<T>`;
- Класс с конструктором без параметров и публичными свойствами;
- Класс с конструктором с одним параметром типа T;
- Произвольный тип `TVALUE` при наличии метода `static TVALUE ConvertTo*(T value)`.

## Валидация значений

В классе можно реализовать кастомную валидацию значений.
Каждое впервые запрошенное значение будет передано в метод Validate

```c#
  public override void Validate(string key, object value)
  {
      // ...
  }
```

## Документирование

Для документирования параметров используется атрибут `Summary`

```c#
  [ConfigDir.Summary("Имена...")]
  IList<string> Names { get; }
```

