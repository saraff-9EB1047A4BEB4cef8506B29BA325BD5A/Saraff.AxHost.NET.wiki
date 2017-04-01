# IAxHost Interface
## Syntax
```c#
[ComVisible(true)](ComVisible(true))
[Guid("3A0972A6-BF82-440A-8097-D0B8F802B5C8")](Guid(_3A0972A6-BF82-440A-8097-D0B8F802B5C8_))
[InterfaceType(ComInterfaceType.InterfaceIsIDispatch)](InterfaceType(ComInterfaceType.InterfaceIsIDispatch))
public interface IAxHost:IDisposable
```
## Methods
```c#
/// <summary>
/// Создает и возвращает описание метода.
/// </summary>
/// <param name="methodName">Имя метода.</param>
/// <returns>Описание метода.</returns>
[DispId(0x60020003)](DispId(0x60020003))
[Description("Создает и возвращает описание метода.")](Description(_Создает-и-возвращает-описание-метода._))
MethodDescriptor CreateMethodDescriptor(string methodName);
```

```c#
/// <summary>
/// Выполняет указанный метод и возвращает результат.
/// </summary>
/// <param name="methodDescriptor">Описание метода.</param>
/// <returns>Результат.</returns>
[DispId(0x60020004)](DispId(0x60020004))
[Description("Выполняет указанный метод и возвращает результат.")](Description(_Выполняет-указанный-метод-и-возвращает-результат._))
object PerformMethod(MethodDescriptor methodDescriptor);
```

```c#
/// <summary>
/// Добавляет параметр компонента.
/// </summary>
/// <param name="param">Значение параметра.</param>
[DispId(0x60020005)](DispId(0x60020005))
[Description("Добавляет параметр компонента.")](Description(_Добавляет-параметр-компонента._))
void AddComponentParameter(object param);
```

```c#
/// <summary>
/// Загружает и инициализирует компонент.
/// </summary>
[DispId(0x60020006)](DispId(0x60020006))
[Description("Загружает и инициализирует компонент, указанный в ApplicationTypeName.")](Description(_Загружает-и-инициализирует-компонент,-указанный-в-ApplicationTypeName._))
void Load();
```

```c#
/// <summary>
/// Освобождает ресурсы занятые компонентом.
/// </summary>
[DispId(0x60020007)](DispId(0x60020007))
[Description("Освобождает ресурсы занятые компонентом.")](Description(_Освобождает-ресурсы-занятые-компонентом._))
void Dispose();
```
## Properties
```c#
/// <summary>
/// Возвращает или устанавливает имя пользовательского элемента управления.
/// </summary>
/// <remarks>Имя имеет формат: "имя файла сборки"!"полное имя элемента управления"</remarks>
/// <example>MyAssembly.dll!MyNamespace.MyControl</example>
[DispId(0x60020001)](DispId(0x60020001))
string ApplicationTypeName {
    [Description("Возвращает или устанавливает имя пользовательского элемента управления.")](Description(_Возвращает-или-устанавливает-имя-пользовательского-элемента-управления._))
    get;
    set;
}
```

```c#
/// <summary>
/// Возвращает или устанавливает рабочий каталог.
/// </summary>
[DispId(0x60020002)](DispId(0x60020002))
string WorkingDirectory {
    [Description("Возвращает или устанавливает рабочий каталог.")](Description(_Возвращает-или-устанавливает-рабочий-каталог._))
    get;
    set;
}
```
## Remarks
Интерфейс компонента хостинга для пользовательских элементов управления в приложениях c неуправляемым кодом.