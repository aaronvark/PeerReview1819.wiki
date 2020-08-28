Here is an example meant to make it as obvious as possible what parts are **user defined** and what parts are **C# format**
```csharp
// 1. Declare a delegate type [StupidName], linked to a specific function signature [float ...( int, float )]
public delegate float StupidName( int variableName, float someOtherVariable );

public class SomeClass : MonoBehaviour {
    // 2. Instantiate a delegate instance, using the name you selected [StupidName] (like a type)
    private StupidName myDelegateInstance;
    
    private void Start() {
        // 3. Store a function reference [the function name with ()] inside of the delegate instance
        myDelegateInstance += MyFunction;
    }

    private void OnDestroy() {
        // 3. Store a function reference [the function name with ()] inside of the delegate instance
        myDelegateInstance -= MyFunction;
    }

    private void Update() {
        // 4. Call the delegate instance (as if it was a function)
        // this null check is useful, because delegate instances can be empty
        if ( myDelegateInstance != null ) myDelegateInstance(1, 2f);
    }
    
    private float MyFunction( int variableNames, float doNotMatter ) {
        //does something!
    }
}
``` 

[Here is a more practical example, which represents an Observer Pattern](http://pong.hku.nl/~aaron.oostdijk/unity/kgdev1/walking_around.unitypackage)