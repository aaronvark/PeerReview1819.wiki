This is a basic class-based Finite State Machine, that relies on states that handle input internally. It also does not define transitions ahead of time, but lets states themselves control transition flow. This makes it less visible up-front which transitions are happening, and means you need to be careful that states don't become too large or gain too many transitions. Another limiting factor is the fact states are new()'d when transited to, meaning that this setup is not recommended for states managing data.

```csharp
public delegate void SimpleStateEvent(ISimpleState state);

public interface ISimpleState
{
    SimpleStateEvent OnStateSwitch { get; set; }
    void Start();
    void Run();
    void Complete();
}

public class SimpleFSM
{
    ISimpleState currentState;
    public SimpleFSM(ISimpleState firstState)
    {
        SwitchState(firstState);
    }

    public void Update()
    {
        if ( currentState != null )
        {
            currentState.Run();
        }
    }

    public void SwitchState(ISimpleState _newState)
    {
        //clean up
        if ( currentState != null)
        {
            currentState.OnStateSwitch -= SwitchState;
            currentState.Complete();
        }

        //initialize
        _newState.Start();
        _newState.OnStateSwitch += SwitchState;

        //store current
        currentState = _newState;
    }
}

public class Asleep : ISimpleState
{
    public SimpleStateEvent OnStateSwitch { get; set; }

    public void Start()
    {

    }

    public void Run()
    {
        if ( Input.GetMouseButtonDown(0))
        {
            OnStateSwitch(new Awake());
        }
    }

    public void Complete()
    {

    }
}

public class Awake : ISimpleState
{
    public SimpleStateEvent OnStateSwitch { get; set; }
    private float timer = 0;

    public void Start()
    {
        timer = 0;
    }

    public void Run()
    {
        timer += Time.deltaTime;
        if ( timer > 10)
        {
            OnStateSwitch(new Asleep());
        }
    }

    public void Complete()
    {

    }
}
```