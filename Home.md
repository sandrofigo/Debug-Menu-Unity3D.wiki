# Quick Start

First you need to add the Debug Menu to your Unity project. You can do this in several ways:

* Add the package to the Unity package manager using the HTTPS URL of this repository **(recommended)**
* Download the whole repository as a .zip and place the contents into a subfolder in your assets folder
* Fork the repository and add it as a submodule in git

After that you can simply use the method attribute `DebugMethod` on any instance method on a `MonoBehaviour`.
```csharp
using DebugMenu;
using UnityEngine;

public class Foo : MonoBehaviour
{
    [DebugMethod]
    public void Bar()
    {
        Debug.Log("Hello World!");
    }
}
```

In this example, when the component `Foo` is attached to a game object that is active in the scene and you enter play mode, you can press <kbd>F3</kbd> to open the Debug Menu at runtime.

Additional features and explanations for attributes can be found on the [Attribute Usage](https://github.com/sandrofigo/Debug-Menu-Unity3D/wiki/Attribute-Usage) page.