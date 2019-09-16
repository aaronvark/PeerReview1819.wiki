One of the practical examples of injecting interfaces as dependencies. In this case, it's the implementation of the enemy behaviour **closer together == stronger**, and how you could achieve that through a manager responsibility.

```csharp
public interface IManager<T> where T : IEntity
{
    List<T> GetOthersInRangeOf(T managedEntity, float range);
}

public interface IEntity
{
    Vector3 Position { get; }
}

public delegate void InstanceCallback<T>(T instance);

public class Enemy : IEntity
{
    public event InstanceCallback<Enemy> OnDeath;
    public Vector3 Position
    {
        get;
    }

    private IManager<Enemy> manager;
    private int strength = 0;

    public Enemy(IManager<Enemy> _manager)
    {
        manager = _manager;
    }

    public void UpdateMe()
    {
        // strength in numbers!
        List<Enemy> nearbyEnemies = manager.GetOthersInRangeOf(this, 10f);
        strength = nearbyEnemies.Count;
    }

    private void Death()
    {
        OnDeath.Invoke(this);
    }
}


public class EnemyManager : IManager<Enemy>
{
    private List<Enemy> enemies = new List<Enemy>();

    public EnemyManager()
    {
        for( int i = 0; i < 100; ++i)
        {
            //dependency injection
            enemies.Add(new Enemy(this));
        }
    }

    public void Update()
    {
        foreach (Enemy e in enemies)
        {
            e.UpdateMe();
        }
    }

    public List<Enemy> GetOthersInRangeOf(Enemy _source, float _range)
    {
        Vector3 _p = _source.Position;
        List<Enemy> _inRange = new List<Enemy>();

        foreach (Enemy e in enemies)
        {
            if (e == _source) continue;

            else if (Vector3.Distance(_p, e.Position) <= _range)
            {
                _inRange.Add(e);
            }
        }

        return _inRange;
    }
}
```