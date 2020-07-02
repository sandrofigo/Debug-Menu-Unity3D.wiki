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

### Use Return Value

### Parameters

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