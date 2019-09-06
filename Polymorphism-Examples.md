A simple example of virtual overrides, in which the cat only eats cat food, and the dog also eats the abstract food... 
```csharp
public class Animal
{
    public virtual void Eat()
    {
        Debug.Log("Om Nom, abstract eten");
    }
}

public class Cat : Animal
{
    public override void Eat()
    {
        Debug.Log("Om Nom, kattenbrokjes");
    }
}

public class Dog : Animal
{
    public override void Eat()
    {
        Debug.Log("Om Nom, hondenvoer");
        base.Eat();
    }
}

public class SomeClass : MonoBehaviour
{
    void Start()
    {
        Animal[] animals = new Animal[10];
        for( int i = 0; i < 10; ++i )
        {
            if ( i % 3 == 0 ) animals[i] = new Dog();
            else              animals[i] = new Cat();
        }
        
        for( int i = 0; i < 10; ++i )
        {
            animals[i].Eat();
        }
    }
}
```

A similar example, but here indicating that the base call does not necessarily go only a single step up, if the direct super class doesn't implement this particular function.

```csharp
public class UIElement
{
    public virtual void RightClick()
    {
        //register that a RightClick happened, to block any UI behind from reacting
    }
}

public class UIButton : UIElement
{

}

public class InformationButton : UIButton
{
    public override void RightClick()
    {
        //display special info related to this button
        base.RightClick();
    }
}
```