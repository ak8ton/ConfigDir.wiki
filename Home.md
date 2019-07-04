# ConfigDir

Менеджер конфигураций для интеграционных или системных
автоматических тестов на платформе DotNet.

Предназначен для описания модели данных конфигурации,
и предоставления доступа к значениям настроек.
Предоставляет возможность документирования параметров,
а так-же логирования и валидации их значений.

Упрощает поддержку нескольких тестовых стендов
за счёт структурирования их настроек на этапе разработки тестов.
И сборки целевых конфигураций для разных стендов
на этапе компиляции или развёртывания проекта автотестов.

## Установка

Сборки актуальных версий ConfigDir можно найти на 
[www.nuget.org/packages/ConfigDir/](https://www.nuget.org/packages/ConfigDir/)

Исходный текст на 
[github.com/ak8ton/ConfigDir](https://github.com/ak8ton/ConfigDir)

## Примеры использования

1. Пример проекта на DotNet Framevork с использованием файла *.testsettings
   и сборкой целевой конфигурации на этапе развёртывания автотестов
   [ConfigDir/Examples/FrameworkAndTestsettings/UnitTests/Tests.cs](https://github.com/ak8ton/ConfigDir/blob/master/Examples/FrameworkAndTestsettings/UnitTests/Tests.cs)

2. Пример проекта на DotNet Core с использованием файла *.runsettings
   и сборкой всех конфигураций стендов на этапе сборки автотестов
   [ConfigDir/Examples/DotNetCoreAndRunsettings/UnitTests/Tests.cs](https://github.com/ak8ton/ConfigDir/blob/master/Examples/DotNetCoreAndRunsettings/UnitTests/Tests.cs)


## Документация

[Описание модели данных конфигурации](TypeBinding)

[Структурирование настроек](FileNameFormat)

[Сборка целевых конфигураций](Building)

[Классы и интерфейсы ConfigDir](Index)
