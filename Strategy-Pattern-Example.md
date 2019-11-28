Below is a basic example of how a strategy pattern could look in Unity. Important parts are that the class using a strategy instance talks to it through an interface, and that this instance could be changed at runtime. This is a great addition for tool extensibility, because it allows people that use your tools to create their own implementations, and inject them without your tool code needing to change.

```csharp
using System.Collections;
using System.Collections.Generic;
using UnityEngine;

public interface INumberGenerator
{
    int GetNumber();
}

public class RandomNumberGenerator : INumberGenerator
{
    public int GetNumber()
    {
        return Random.Range(int.MinValue, int.MaxValue);
    }
}

public class SequenceNumberGenerator : INumberGenerator
{
    int current = 0;
    public int GetNumber()
    {
        return current++;
    }
}

public class Context
{
    INumberGenerator myGenerator;

    public Context(INumberGenerator instance)
    {
        // Default
        myGenerator = instance;
    }

    public void SetGenerator(INumberGenerator newGenerator)
    {
        myGenerator = newGenerator;
    }

    private void Update()
    {
        Debug.Log(myGenerator.GetNumber());
    }
}
```