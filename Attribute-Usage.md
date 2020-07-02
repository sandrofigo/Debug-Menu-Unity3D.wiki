## DebugMethod

The `DebugMethod` attribute can be used on any instance method of a `MonoBehaviour`.

### Custom Path

The `Path` property can be used to specify a custom path for the Debug Menu buttons. Different levels are separated with `/`.

```csharp
[DebugMethod(Path = "MyPath/Sub1/Sub2")]
private void Foo()
{
    // ...
}
```

### Custom Name

The `Name` property can be used to override the name of the button that executes the marked method.

```csharp
[DebugMethod(Name = "My Custom Name")]
private void Foo()
{
    // ...
}
```

### Use Return Value

The last return value of each invoked method through the Debug Menu is cached and can be used in subsequent method invocations, when the `UseReturnValue ` property is set to true. The method that uses the property must have the correct parameters (one parameter with the expected type).

```csharp
// Return a simple `GameObject`; the Debug Menu stores the return value for later use
[DebugMethod]
private GameObject CreateGameObject()
{
    GameObject g = new GameObject("My GameObject");
    return g;
}

// If we first invoke 'CreateGameObject()' and then the method below,
// we will see "My GameObject" printed to the Unity console
[DebugMethod(UseReturnValue = true)]
private void UseReturnValue(GameObject input)
{
    Debug.Log(input.name);
}
```

### Parameters

By simply passing parameters to the `DebugMethod`, multiple buttons will be generated, that pass the respective parameter to the invoked method.

```csharp
// This will create three buttons that invoke the method with the respective parameter (1, 2, 3).
[DebugMethod(1, 2, 3)]
private void Foo(int i)
{
    Debug.Log(i);
}
```

## DebugMethodPriority

The `DebugMethodPriority` attribute is a class attribute that controls the ordering of the generated buttons. Classes with a higher priority place their buttons more to the left than others.


```csharp
[DebugMethodPriority(99)]
public class Foo : MonoBehaviour
{
    [DebugMethod]
    private void Bar()
    {
        // ...
    }
}
```