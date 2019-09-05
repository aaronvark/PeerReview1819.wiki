This **interface declaration** contains a **function prototype**. It does not *define a body* but it does declare the *return type* (void), *name* (Click), and *parameters* ().
```csharp
public interface IClickable {
    void Click(int x, int y);
}
```
We can indicate that the type SomeClass **implements** the interface IClickable, which is done similarly to how you indicate it **inherits** from MonoBehaviour.

**Note**: You can *inherit* only once, but you can *implement* as many time as you'd like
```csharp
public class SomeClass : MonoBehaviour, IClickable {
    // Note that the function is public. All interface implementations must be public.
    public void Click(int xName, int yName) {
        //TODO: do something!
    }
}
```