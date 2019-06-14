# Привязка к типам

Модель данных конфигурации описывается в коде и включает в себя: структуру конфига, описание параметров, типизацию значений и правила валидации.



Привязка к типам выполняется через описание
интерфейса или абстрактного класса
с нереализованными (abstract) свойствами
доступными для чтения (или чтения и записи)

Привязка к интерфейсу

public interface INames
{
// Свойства доступные только для чтения
T Option1 { get; }
T Option2 { get; }

// Свойства доступные для чтения и записи
T OptionN { get; set;}
}

// Интерфейс можно наследовать от IConfig 
// если требуется доступ к объекту Finder
public interface IConfigRoot : ConfigDir.IConfig
{
T Option1 { get; }
}

// Привязка в абстрактному классу
// Класс должен быть унаследован от Config
public abstract class Services : ConfigDir.Config
{
public abstract T Service1 { get; }
public abstract T Service2 { get; }
public abstract T Service3 { get; }

}



## Поддерживаемые типы значений

как показано выше привязка выполняется к публичным абстрактным свойствам

```c#
T Option { get; }
// или
T Option { get; set; }
```

  **где T:**

- вложенный объект конфигурации - интерфейс или абстрактный класс унаследованный от ConfigDir.Config;

- Любой стандартный тип C#;
- IList<T>, ICollection<T> или IEnumerable<T>;
- Класс с конструктором без параметров и публичными свойствами;

- Класс с конструктором с одним параметром типа T;

- Произвольный тип TVALUE при наличии метода TVALUE ConvertTo*(T value).

## Валидация значений
Каждое впервые запрошенное значение будет передано в метод Validate
Тип значения 

свойства значения которых проверяются 

В классе можно реализовать кастомную валидацию значений

```c#
public override void Validate(string key, object value)
{
	Console.WriteLine();
	Console.WriteLine($"Выполняется проверка корректности значения {key} ={value}");

	if (value is string strValue)
	{
		if (strValue.Contains("GOOD_CODE"))
		{
			Console.WriteLine("Код имеет допустимое значение");
			return;
		}
	}

	throw new Exception("Ошибка валидации значения");
}
```





## Документирование


Для документирования параметров используется атрибут Summary

[ConfigDir.Summary("Имена сущьностей. Завият от тестового стенда")]
INames Names { get; }

