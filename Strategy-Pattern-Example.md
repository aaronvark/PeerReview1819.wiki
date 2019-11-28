Below is a basic example of how a strategy pattern could look in Unity.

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