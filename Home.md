Welcome to the PeerReview1819 wiki!

# Code Snippets

## Week 1
### Players, Bullets & Enemies
<pre>
class Player {
    public Gun myGun;
    public Player() {
        myGun = new Gun(this);
    }
    public void Shoot() {
        myGun.Fire();
    }
    public void Hit(Enemy _enemy) {
        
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
</pre>

## Week 2

## Week 3