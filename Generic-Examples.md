Here's some totally unpractical code that nonetheless explains everything you could do with a generic.
```csharp
//all the stuff you could think of doing, in one place

//declare a generic type as a delegate variable
public delegate void    SomeDelegate<T>(T variable);

//declare a generic type as the return type of a delegate
public delegate T       YetAnotherDelegate<T>();

//declare a generic type as part of an interface
public interface IThingKeeper<T>
{
    //here we can use T as if it exists, because we declared it "<T>" above
    T GetTheThing();
}

//declare a generic type (with restriction "must implement IThingKeeper<int>")
// as part of a class
public class SomeClass<T> where T : IThingKeeper<int>
{
    //using a generic delegate, here we define the unknown as "int"
    public SomeDelegate<int> myIntDelegate;
    public YetAnotherDelegate<int> myIntDelegateWithReturn;

    //using a generic type as a variable called myThingKeeper
    // because we know it's an IThingKeeper!
    public T myThingKeeper;

    void Start()
    {
        //using the delegates doesn't change
        myIntDelegateWithReturn = MyFunction;
        myIntDelegateWithReturn();

        //we can get the thing from the thing keeper
        int myThing = myThingKeeper.GetTheThing();

        //So now we have a thing...
        Debug.Log(myThing);
    }

    //declare a generic function, so we can use the unknown type as a variable
    public Transform GetTransform<A>(A variable) where A : MonoBehaviour
    {
        //we can access the transform, because A "is a" MonoBehaviour
        return variable.transform;
    }

    //int version of the generic delegate signature
    int MyFunction()
    {
        return myThingKeeper.GetTheThing();
    }
}

//for good measure, here's a class that implements IThingKeeper<int>
public class ThingKeeperInt : IThingKeeper<int>
{
    public int GetTheThing()
    {
        return 1;
    }
}
```

So now you must be thinking... but *why on earth would I use this?*, good question! Here's a more practical example.

```csharp
//here we enforce that this pool will always want a component type to work with
public class ObjectPool<T> where T : Component
{
    List<T> objects;
    public ObjectPool<T>( Object prefab, int size )
    {
        if ( prefab.GetComponent<T>() == null )
        {
            throw new NullReferenceException("Prefab does not contain component of type "+typeof(T).ToString());
        }
        
        objects = new List<T>(size);
        for( int i = 0; i < size; ++i )
        {
            objects.Add( GameObject.Instantiate(prefab).GetComponent<T> );
        }    
    }
}

public class Gun
{
    
}
```