[Back to Home](https://github.com/aaronvark/PeerReview1819/wiki)
## Players, Bullets & Enemies
```csharp
class Player {
    public Gun myGun;
    public Player() {
        // this is an example of passing a reference to objects you manage, so they know who you are
        myGun = new Gun(this);
    }
    public void Shoot() {
        myGun.Fire();
    }
    public void Killed(Enemy _enemy) {
        //success!
    }
}

class Gun {
    Player myOwner;
    public Gun( Player _owner ) {
        myOwner = _owner;
    }
    public void Fire() {
        Bullet b = new Bullet(myOwner);
    }
}

class Bullet {
    Player myOwner;
    public Bullet( Player _owner ) {
        myOwner = _owner;
    }
    // this is an example of where the game engine facilitates communication (physics collisions)
    public void HitEnemy( Enemy _enemy ) {
        if ( _enemy.Hit() ) {
            myOwner.Killed(_enemy);
        }
    }
}

class Enemy {
    int health;
    public Enemy() {
        health = 10;
    }
    // this function returns true if the enemy dies from being hit
    public bool Hit() {
        health -= 1;
        return ( health <= 0 );
    }
}
```