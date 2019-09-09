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
public interface IObjectPooler
{
    void Return(PoolableBehaviour c);
}

public class ObjectPool<T> : IObjectPooler where T : PoolableBehaviour
{
    private GameObject prefab;
    private int size = 0;

    //useful for fixed sizes, or growing sets
    // biggest issue here is: what size of pool do we allow?
    //                         should it just grow indefinitely? or not at all?
    // private List<T> objects;
    // private int index = 0;

    //useful for fixed size, fetch & return structures
    // biggest issue here is: how do objects get returned??
    private Stack<T> objectStack;

    public ObjectPool(GameObject _prefab, int _size )
    {
        if (_prefab.GetComponent<T>() == null )
        {
            throw new System.NullReferenceException("Prefab does not contain component of type "+typeof(T).ToString());
        }

        prefab = _prefab;
        size = _size;

        //objects = new List<T>(_size);
        objectStack = new Stack<T>(_size);
        for (int i = 0; i<_size; ++i )
        {
            Spawn();
        }    
    }

    public T GetNext()
    {
        // strategy 1: loop through fixed size list with index
        //   ignores if objects have "lived out their use"
        //T component = objects[index];
        //index = index++ % objects.Count;

        //strategy 2: pop a stack, if it's empty, add more
        if ( objectStack.Count == 0)
        {
            Spawn();
        }
        T component = objectStack.Pop();


        component.gameObject.SetActive(true);
        return component;
    }

    public void Return( PoolableBehaviour c ) 
    {
        c.gameObject.SetActive(false);
        objectStack.Push((T)c);
    }

    private void Spawn()
    {
        T c = Object.Instantiate(prefab).GetComponent<T>();
        // objects.Add(c);
        c.owner = this;
        objectStack.Push(c);
    }
}

public abstract class PoolableBehaviour : MonoBehaviour
{
    public IObjectPooler owner;
    protected void Recycle()
    {
        owner.Return(this);
    }
}
```