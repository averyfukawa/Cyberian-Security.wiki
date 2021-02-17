
# Git

## Commit Description

### Starter

#### `[ADD]`

Use if file(s) or new functionality was added

#### `[CHANGE]`

Use if file(s) has been changed/edited/updated

#### `[REMOVE]`

Use if  file(s) were removed

#### `[FIX]`

Use if file(s) were not intentionally changed, but some issue was fixed

### Description

#### If `[ADD]`, `[REMOVE]`

Provide a name (or team-recognizable alias) for the affected file(s)

#### If  `[CHANGE]`,  `[FIX]`

Address or describe the resolved problem or the change of file(s)
## Commit example:

[ADD] Movement script for player

[CHANGE] SFX Script public static variables to just public

[FIX] Bug where clicking in empty spaces would give array out of bounds exception in highlighter script

[REMOVE] Redundant prototyping scripts that were unused

## Commit Structure

 * Keep the commits atomic
	 * One commit should address one problem/change
	 * Split a larger commit into few small ones
	 * Ideally keep a commit as 1 changed file (+ 1 `*.meta` file)

 * **Important:** Include the `*.meta` file(s) corresponding to your original file(s) (if changed)
 * Do not include any changes that have nothing to do with the commit's intent

# Code conventions

## Order

```csharp
[public|protected|private|internal]
[abstract|virtual|override|sealed]
static readonly [const] Name
```

## Variables & access modifiers

### Private members

```csharp
private Type _fieldName;

[SerializedField]
private Type _serializedField;
```

### Protected members

```csharp
protected Type _fieldName;
```

### Public members

```csharp
public Type fieldName;
```

### Static readonly fields

```csharp
static readonly StaticReadonlyField;
```

### Methods

```csharp
MethodName()
```

### Properties

```csharp
PropertyName { get; set; }
```

### Events

```csharp
EventName
```

### Constants

```csharp
ConstantName
```

### Enums

```csharp
enum EnumName
{
	EnumValue1,
	EnumValue2
}
```

### Interfaces

```csharp
interface IName { }
```

### Types

```csharp
TypeName
```
### Namespace

```csharp
namespace NamespaceName.SubNamespace
```

### Local variables

```csharp
[var|Type] variableName;
```

### Parameters

#### Method

```csharp
methodParameter
```

#### Type

```csharp
<TTypeParameter>
```

## Brackets

```csharp
keyword
{
	// Code
}
```
