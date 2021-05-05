# Overview

For this project, I will be discussing and refactoring code from a school project last semester that I decided to take to the next step and continue to work on myself. I wrote a majority of the code for the project, and I will be refactoring any code that I revisit, and write any new code in as functional and clean of a way as possible. For the project, my main goal is to implement every high-level function in a way that is easy enough for anyone to understand, as well as use some of the new programming techniques I learned in this class to help transform what I write from a science to an art.

## A Note on Game Development
Obviously, the fundamentals of game development kind of fight against the principals of functional programming: the essence of video games is that you change your environment, while functional programming sees that as a dirty side effect. Since I am writing code for a game, I can't make many functions pure, but I will do my best to talk about the *why* on particular functions, and explain what I would do if I could.
Also, I have never messed with lambdas, delegates, or currying in C# before this project, so (as per project grading) I can confidently vouch that every single bullet point can be enthusiastically checked.

### Beginning
To start, I need to do some things to the health controller that the player, all enemies, and bosses have, and it needs a major refactoring. I'll paste the original code down below.

`
    [SerializeField] int maxHealth;

    public int MaxHealth 
    { 
        get { return maxHealth; }
    }

    private int currentHealth;
    public int CurrentHealth
    {
        get { return currentHealth; }
    }

	public float HealthPercent
	{
		get { return (float)currentHealth / (float)maxHealth; }
	}



	private bool isAlive;
    public bool IsAlive
    {
        get { return isAlive; }
    }

    private bool canInvulnerable = false;
    private bool isInvulnerable = false;
    public bool IsInvulnerable
    {
        get { return isInvulnerable; }
    }
    private float invulnTime = .15f; //This is how long the invincibility lasts
    private float invulnCounter = 0f;

    private int defense;
    public int Defense
    { get { return defense; } }
    private bool regen = false;
    private int regenAmount;
    private float regenTime;
    private float regenCounter;

    void OnEnable()
    {
        currentHealth = maxHealth;
        isAlive = true;
        defense = 0;
        regen = false;
    }

    public void UpdateInvuln(float time) //since only the player needs this, just update from their update method.
    {
        if(canInvulnerable)
        {
            if(isInvulnerable)
            {
                invulnCounter += time;
                if(invulnTime < invulnCounter)
                {
                    isInvulnerable = false;
                    invulnCounter = 0;
                }
            }
        }

        if(regen && isAlive)
        {
            regenCounter += time;
            if(regenCounter > regenTime)
            {
                regenCounter = 0;
                Heal(regenAmount);
            }
        }
    }

    public bool TakeDamage(int damageAmount)
    {


        if(canInvulnerable)
        {
            if(isInvulnerable) //If this object can be invulnerable and it is, then don't take damage
            {
                return true;
            }
            else //If this object can be invulnerable but isn't, then take damage and set invulnerability
            {
                isInvulnerable = true;
                //take damage
                return DamageCalculation(damageAmount);
                
            }
            
        }

        //take damage
        return DamageCalculation(damageAmount);
    }

    private bool DamageCalculation(int _damageAmount)
    {
        int damageToTake;

        if(_damageAmount <= defense)
        {
            damageToTake = 1;
        }
        else
        {
            damageToTake = _damageAmount - defense;
        }    

        currentHealth -= damageToTake;
        if (currentHealth < 1)
        {
            isAlive = false;
            return false;
        }
        else
        {
            return true;
        }

    }

    public void Heal(int healAmount)
    {
        currentHealth += healAmount;
        if(currentHealth > maxHealth)
        {
            currentHealth = maxHealth;
        }

    }

    /// <summary>
    /// Increases the max health by a certain percent and also heals by that amount. Truncates.
    /// </summary>
    /// <param name="increasePercent"></param>
    public void IncreaseMaxHealth(int amount)
    {
        maxHealth += amount;
        Heal(amount);
    }

    public void SetMaxHealth(int amount)
    {
        //If the new amount is greater than the old, then set the health to the new amount and heal the difference
        if(amount == maxHealth)
        {
            return;
        }
        if(amount > maxHealth)
        {
            int tempHeals = maxHealth - currentHealth;
            maxHealth = amount;
            Heal(tempHeals);
        }
           
        
    }

    public void CanInvulnerable()
    {
        canInvulnerable = true;
    }

    public void CanRegen(int _regenAmount, float _timeToRegen)
    {
        if(regenAmount == _regenAmount && regenTime == _timeToRegen)
        {
            return; //bail out if you aren't changing values
        }
        regen = true;
        regenAmount = _regenAmount;
        regenTime = _timeToRegen;
        regenCounter = 0;
    }
    public void IncreaseDefense(int amount)
    {
        defense += amount;
    }
    public void SetDefense(int amount)
    {
        defense = amount;
    }

    public void SetInvuln(float _invulnTime)
    {
        canInvulnerable = true;
        invulnTime = _invulnTime;
    } 
`

As I am refactoring the code, a lot of it will be morphing to fit the needs of my new vision of the game, so not everything is a 1:1 replacement of the old code, but I think overall the new code is a lot cleaner.

### First Attempts
This is more language-specific than anything else, but I tried for a while to use delegates following some online blogs, but to no avail. I've *technically* used them before in my code, but that was me copy-pasting things that happened to work, and not me understanding what was going on. My first attempt was to create a delegate (which to my understanding is just a function that can be created and called) but I couldn't get the syntax to be correct for something that seems useful. By default, Unity doesn't include the 'using System;' statement, so I added that to actually be able to use Func<>, and I think it worked out for the better. 

For the first functional-as-can-be function, I wanted the CanRegen function to make a lot more sense. In the game, some enemies will have regen, some won't, and because a single enemy-entity will be enabled/disabled (object pooler stuff) many times throughout, I figured it would make sense for this function to be a lot smarter. My goal with this is to rename it to ToggleRegen and accept either no paramaters (to toggle it on or off) or an int and a float (to enable it with those values). This is my gut instinct for the rough implementation:

` public Func<int, float, bool> ToggleRegenTest = (int _regenAmount, float _timeToRegen) => { return true; };`

This function takes in an int and float, and returns a bool. This isn't  what I want though, and apparently C# also supports 'Actions', which don't return anything, they just *do*. This seems like exactly what I want from my ToggleRegen function, but it also kind of catches me off guard though, since isn't functional programming all about passing information? This 'Action' instead of a 'Func' *directly violates the functional programing paradigm*, but is a must for Game Development. Obviously, nothing about this could be pure even if I wanted it to.

This is the syntax I want to use as well as the output I would expect.


```

//Assume that myObj is an object's health controller script
//Calling the HealthController's ToggleRegen function

//Enable/Disable
myObj.ToggleRegen();


//Enable with certain params
myObj.ToggleRegen(5)(1.5);

```


So can I make it pure? I'm honestly not too sure. I could easily accomplish something similar to this with two ToggleRegen functions, one that takes in no parameters and one that takes in an int, float, but that isn't functional. The definition of a pure function is a function that does the same thing every time with a given input, and it also can't mutate its environment. I guess this could be mitigated, but ugly and impractical, like so:


```

//Assume that myObj is an object's health controller script
//Calling the HealController's ToggleRegen function

//Enable/Disable
myObj.ToggleRegen(myObj.CanRegen);

//Enable with certain params
myObj.ToggleRegen(5)(1.5)(myObj.CanRegen);


```







