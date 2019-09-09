This is an example of a simple object pool that stores a fixed amount of instantiated prefabs, and hands them out when they are requested. It does not contain any way to return the object, which it thus assumes will be handled by the person requesting the object.
```csharp
//Example of a fixed size object pool
//  that does not feature a "return object"
public class SimpleObjectPool
{
    private List<GameObject> pool;
    private GameObject prefab;
    private int currentIndex = 0;

    public SimpleObjectPool(GameObject _prefab, int size)
    {
        prefab = _prefab;

        pool = new List<GameObject>(size);
        for( int i = 0; i < size; ++i )
        {
            Spawn();
        }
    }

    public GameObject GetNext()
    {
        GameObject obj = pool[currentIndex];
        currentIndex = ++currentIndex % pool.Count;
        obj.SetActive(true);
        return obj;
    }

    private void Spawn()
    {
        GameObject obj = Object.Instantiate(prefab);
        obj.SetActive(false);
        pool.Add(obj);
    }
}
``` 