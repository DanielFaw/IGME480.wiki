# Overview

For this project, I will be discussing and refactoring code from a school project last semester that I decided to take to the next step and continue to work on myself. I wrote a majority of the code for the project, and I will be refactoring any code that I revisit, and write any new code in as functional and clean of a way as possible. For the project, my main goal is to implement every function in a way that is easy enough for anyone to understand, as well as use programming techniques that would have made my life easier if I implemented beforehand.

## Beginning
To start, I need to do some things to the health controller that the player, all enemies, and bosses have, and it needs a major refactoring. I'll paste the code down below.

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
    }`

As I am refactoring the code, a lot of it will be morphing to fit the needs of my new vision of the game, so not everything is a 1:1 replacement of the old code, but I think overall the new code is a lot cleaner. The only weird part that needs outside explanation is that enemies are object pooled, which is why there are a few methods for resetting health and things like that. I will discuss changes to the code individually as I see fit.



