# Overview

For this project, I will be discussing and refactoring code from a school project last semester that I decided to take to the next step and continue to work on myself. I wrote a majority of the original code for the project in Unity C#, and I will be refactoring any code that I revisit as well as write any new code in as functional and clean of a way as possible. For the project, my main goal is to implement every high-level function in a way that is easy enough for anyone to understand, as well as use some of the new programming techniques I learned in this class to help transform what I write from a science to a form of art.

## A Note on Game Development
Obviously, the fundamentals of game development kind of fight against the principals of functional programming: the essence of video games is that you change your environment, while functional programming sees that as a dirty side effect. Since I am writing code for a game, I can't make many functions pure, but I will do my best to talk about the *why* on particular functions, and explain what I would do if I could.
Also, I have never messed with lambdas, any delegates, or currying in C# before this project, so (as per project grading) I can confidently vouch that every single bullet point can be enthusiastically checked, with the exception being the last one, which can be checked off with a nod and a goofy smile.

## A Slight Rant and a Thank You
As I am refactoring the code, a lot of it will be morphing to fit the needs of my new vision of the game, so not everything is a 1:1 replacement of the old code, but I hope overall the new code will be a lot cleaner and easier to understand. 

**The rest of this section doesn't really pertain to the project, but I did kind of feel like venting it out. If you're busy grading all of these, just go ahead and go to the next section 'First Attempts'**

Honestly, just looking at the way I programmed last semester makes me wish I had taken this class sooner. I won't lie, I didn't get the best grasp of functional programming, but the way I think about code in general has taken leaps and bounds because of the way you taught the class, and me being interested in some topics to explore further on my own. I definitely used to have a "go in swinging" mentality that lead to a lot of errors, unnoticed bugs, and what I'll call a "tower of cards" approach that would implement my functions as fast as humanly possible, but completely fail and need a rework for the slightest change. 

You won't really see it in this project, but mine and my teammates "card tower" code is absolutely the reason why it has so far been such a pain in the butt to implement anything new. If we had all taken this class before and gotten out of it what I did, I could change under a dozen lines of code in order to switch some things around and get a new map working, instead of already investing hours into tweaking scene-specific things to have it not crash on startup. If you're at all interested to kind of see my frustrations and why this shouldn't be so hard, [here](https://docs.google.com/document/d/1OAhp4uKPmAlskUCfzijnkC8T-NeH_-CJOkNQ-RoYm08/edit?usp=sharing) is a link to the design document of [the game](https://zytion-levin.itch.io/street-magic) that I am remastering. 

But anyways, I can confidently say that your class, and more specifically you, have opened my eyes and taught me more about how to code and think abstractly in ways that I previously genuinely got anxious and impostor-syndromey about, and for that I can't thank you enough. If I end up scoring a co-op during this COVID-19 weirdness it was definitely all your fault :). I wish I could have taken classes in person this semester because I want to thank you in-person, but I'd probably have ended up talking a bit too long between classes about some of the stuff we learned, so maybe it's a good thing that I was locked up at home. I didn't have a camera or a profile picture, so you never saw what I look like, but if [this dude](https://www.instagram.com/jaydeegrate/) ever comes up to you and starts talking, you know where it came from.

### Beginning
To start, I need to do some things to the health controller that the player, all enemies, and bosses have, and it needs a major refactoring. I'll paste the original code down below.

```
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
```


### First Attempts
This is more language-specific than anything else, but I tried for a while to use delegates, funcs, and actions following some online blogs, but to no avail. I've *technically* used delegates before in my code, but that was me copy-pasting things that happened to work, and not me understanding what was going on. My first attempt was to create a delegate (which to my understanding is just a function that can be created and called) but I couldn't get the syntax to be correct for something that seems useful. By default, Unity doesn't include the 'using System;' statement, so I added that to actually be able to use Func<>, which enabled me to at least write some code, but didn't solve too many of my problems. 

For the first functional-as-can-be function, I wanted the CanRegen function to make a lot more sense. In the game, some enemies will have regen, some won't, and because a single enemy-entity will be enabled/disabled (object pooler stuff) many times throughout, I figured it would make sense for this function to be a lot smarter. My goal with this is to rename it to ToggleRegen and accept either no paramaters (to toggle it between on or off) or an int and a float (to enable it with those values). This was my gut instinct for some form of curried implementation:

` public Func<int, float, bool> ToggleRegenTest = (int _regenAmount, float _timeToRegen) => { return true; };`

This function takes in an int and float, and returns a bool. This isn't  what I want though, so using 'Actions', which don't return anything, seems like exactly what I want from my ToggleRegen function. That catches me off guard though, because isn't functional programming all about passing information? This 'Action' instead of a 'Func' *directly violates the functional programing paradigm*, but is a must for Game Development. Obviously, nothing about this could be pure even if I wanted it to. Ideally, this is the syntax I want to use as well as the result I would expect.

```

//Assume that myObj is an object's health controller script
myObj.ToggleRegen(); //Turns regen on if it was previously off, and off if it was previously on
myObj.ToggleRegen(5)(1.5); //Enables regen with 5hp per 1.5 seconds

```

The actual code of the ToggleRegen function doesn't really matter, because neither of these functions are pure. ToggleRegen() would pass 0/2 tests, since not only does it mutate it's environment but it also will NEVER give the same result twice in a row. ToggleRegen(5)(1.5) would at least pass 1/2 tests, since you will have the same output every time, but it still mutates its environment.

So can I make it pure? I don't think so. I could easily accomplish this OOP style with two ToggleRegen functions, one that takes in no parameters and one that takes in an int and float, but that isn't functional. The definition of a pure function is a function that returns the same output every time with a given input, and doesn't mutate its environment. For ToggleRegen(), I could instead make it take an input for on/off which would at least give me the same result every time, but it still has to have a side effect somewhere down the line to be useful to me. So what can I do to make at least *something* functional for a functional programming final paper? Cheat of course! But first...

### Currying functions in C#
Please correct me if I'm wrong, but a lot of what I got out of the class was the importance of currying functions (at least for functional programming). I had seen this before, although I didn't recognize the exact syntax, and it scared the absolute shit out of me. After doing a bit of research into it for C#, I can understand why - it looks 10x more confusing and scary than in Javascript/Observable.

First off is to try and learn how to curry functions and use them as parameters. Messing around with [this blog post](https://www.c-sharpcorner.com/UploadFile/rmcochran/functional-programming-in-C-Sharp-currying/) and some of the official documentation, I was able to get a pretty good idea about the syntax and stuff for C#, with my (painful.) experimentation down below, going from multiplying 2 numbers together to doing that and throwing it on the end of 3 strings.

```
//This would be inside a main method or whatever, 'MultiplyTogether' would be called
Func<int, int, int> MultiplyTogether = (firstNum, secondNum) => firstNum * secondNum;

//And the function you have to make to actually curry it? (this is outside of the main method, I just stuck it in a static class called Helper)
//(I kept it right here because this is kind of the order I made it in, not order of actual code)

public static Func<input1, Func<input2, mainOutput>> 
CurryTwo<input1, input2, mainOutput>
    (this Func<input1, input2, mainOutput> tempFuncName)
{
    return param1 => param2 => tempFuncName(param1, param2);
}

//Now you can curry some stuff. To call it, we're back in the main method, and you have some ugliness going on
int num1 = 5;
int num2 = 4;

//You can just do the currying while you call, but it has an ugly, empty parenthesis at the front
MultiplyTogether.CurryTwo()(num1)(num2);

//To get rid of this, yet ANOTHER function has to be made inside the main method with all of this other stuff.
Func<int, Func<int, int>> MultiplyTwoNumbers = (number1) => (number2) => MutiplyTogether.CurryTwo()(number1)(number2);

//But it's nice, because now if we want to multiply two numbers together by currying them, we can just like you would any other language
MultiplyTwoNumbers(num1)(num2) //output of 20 of course


```


So what about currying multiple functions together?

Well, once you have the functions made, it's basically just like JavaScript. Assuming that this is just a continuation of the above code, I'll add a little bit to it, with the goal of taking 2 functions and calling them in a curry to get an output of: "My favorite way to use functions is definitely not like this, and a cool number is 35"

```
//We now need a different function to curry 3 things together (can be used to add 3 ints or concat 3 strings or anything like that)
//As well as another different function to curry 5 things together (two numbers and three strings)
//So again, these are kind of out on their own in a random class

public static Func<input1, Func<input2, Func<input3, output>>>
    CurryThree<input1, input2, input3, output>
    (
        this Func<input1, input2, input3, output> f
    ) 
{
    return param1 => param2 => param3 => f(param1, param2, param3);
}

public static Func<input1, Func<input2, Func<input3, Func<input4, Func<input5, output>>>>>
    CurryFive<input1, input2, input3, input4, input5, output>
    (
         this Func<input1, input2, input3, input4, input5, output> tempFunction
    )
{
    return a => b => c => d => e => tempFunction(a, b, c, d, e);
}

//Back to main
//The ability to multiply two numbers with a curried function already exists, so now I'll create one for adding 3 strings together
//Also, just incase you don't know about the Func<> in C# (who would for this purpose???), the last param is the output, 
//so <int, int, int, string> would take 3 ints and return a string

Func<string, string, string, string> addStrings = (one, two, three) => one + two + three;

//This gets rid of the ugly CurryThree()
Func<string, Func<string, Func<string, string>>> stringsCurried = (first) => (second) => (third) => addStrings.CurryThree()(first)(second)(third);


//Adding a number after an inputted string
Func<int, string, string> messageThenNum = (number, message) => message + number;
Func<int, Func<string, string>> messageThenNumber = (number) => (message) => messageThenNum.CurryTwo()(number)(message);

//Putting it all together, the final result being multiplying 2 numbers, displaying a string, then tacking the number onto the end
//Currying curry feels kind of illegal, I keep feeling like I'm about to accidentally explicitly cast something and make my PC explode
Func<int, int, string, string, string, string> messageAndMultiply = (num1, num2, string1, string2, string3) => messageThenNumber(MultiplyTwoNumbers(num1)(num2))(stringsCurried(string1)(string2)(string3));

Func<int, Func<int, Func<string, Func<string, Func<string, string>>>>> messageCurried = (num1) => (num2) => (string1) => (string2) => (string3) => messageAndMultiply.CurryFive()(num1)(num2)(string1)(string2)(string3);

//Finally, getting it all together for the desired output
string testMessage = messageCurried(5)(7)("My favorite way to use functions ")("is definitely not like this,")(" and a cool number is ");
//Output: "My favorite way to use functions is definitely not like this, and a cool number is 35"


```


### Big Brain Time

After finding out that I can in fact (painfully.) curry functions, I can get back to The Regen Problem.

In class, we often used objects to wrap information to pass between functions. I knew Javascript could do that with no problem (and Observable by association), but I assumed C# wouldn't have this. I honestly assumed the only way I could have an 'object' of different types would be to have an array of strings, and cast those to whatever primitive I wanted, but after a bit of digging through the documentation, I found out that there is a way to do it just like Javascript, just with more hassle and less flexibility because you know, C#.

### Conclusion
So, after a lot of researching and even more trial and error (about 3.5 hours worth), I came to a dead end on it when time was up. I started to get pretty close, but learning about all of this Func<>, Action<>, and delegate stuff took a long time. I genuinely did sit here for around 12 hours straight and 1. Refactor some code, and 2. Teach myself stuff I was way too afraid to even look at before I started this class. This is what my actual HealthController code ended up looking like:

``` 
[SerializeField]
    int maxHealth;

    public int MaxHealth { get { return maxHealth; } }

    private int currentHealth;
    public int CurrentHealth { get { return currentHealth; } }

    public float HealthPercent { get { return (float)currentHealth / (float)maxHealth; } }

    private bool isAlive;
    public bool IsAlive { get { return isAlive; } }

    private bool isInvulnerable = false;
    public bool IsInvulnerable { get { return isInvulnerable; } }

    private bool canInvulnerable = false;
    private float defaultInvulnTime = 0.3f;
    private float invulnTime; //This is how long the invincibility lasts
    private float invulnCounter = 0f;

    private int defense;
    public int Defense { get { return defense; } }
    private bool regen = false;
    private int regenAmount;
    private float regenTime;
    private float regenCounter;

    private void Start()
    {
        invulnTime = defaultInvulnTime;
    }

    void OnEnable()
    {
        ResetHealthMechanics();
    }

    private void ResetHealthMechanics()
    {
        currentHealth = maxHealth;
        isAlive = true;
        defense = 0;
        regen = false;
        InvulnOn();
    }

    public void Update()
    {
        float currTime = Time.deltaTime;
        UpdateInvuln(currTime);
        UpdateRegen(currTime);
    }

    private void UpdateInvuln(float time)
    {
        if (CurrentlyInvulnerable())
            IncrementInvuln(time);
    }
    private void UpdateRegen(float time)
    {
        if (CurrentlyRegenning())
            IncrementRegen(time);
    }

    private bool CurrentlyRegenning()
    {
        return regen && isAlive;
    }
    private bool CurrentlyInvulnerable()
    {
        return canInvulnerable && isInvulnerable;
    }
    private void IncrementInvuln(float time)
    {
        invulnCounter += time;
        if (invulnTime < invulnCounter)
        {
            isInvulnerable = false;
            invulnCounter = 0;
        }
    }
    private void IncrementRegen(float time)
    {
        regenCounter += time;
        if (regenCounter > regenTime)
        {
            regenCounter = 0;
            ChangeHealth(regenAmount);
        }
    }
    /// <summary>
    /// Makes the HealthController take damage. Returns isAlive
    /// </summary>
    /// <param name="damageAmount"></param>
    /// <returns></returns>
    public bool TakeDamage(int damageAmount, int armorPierce)
    {
        if (CurrentlyInvulnerable())
            return true;
        if (canInvulnerable)
        {
            isInvulnerable = true;
            return DamageCalculation(damageAmount, armorPierce);
        }
        return DamageCalculation(damageAmount, armorPierce);
    }

    private bool DamageCalculation(int damageAmount, int armorPierce)
    {
        //Get the damage to take, cannot be lower than 1
        //Max(damageAmount - (defense - armorPierce), 1) 
        int damageTaken = Mathf.Max(damageAmount - defense + armorPierce, 1); //less algebra for compiler, idk if this matters for add/sub but I know it does for mult/div
        return ChangeHealth(-damageTaken);
    }

    public bool ChangeHealth(int changeAmount)
    {
        currentHealth += changeAmount;
        if (currentHealth > maxHealth)
        {
            currentHealth = maxHealth;
            return true;
        }

        return (currentHealth > 0) ? true : false;
    }

    /// <summary>
    /// Increases the max health by a certain percent and also heals by that amount. 1 = 100% = no change
    /// </summary>
    /// <param name="increasePercent"></param>
    public void ChangeMaxHealth(float percentChange)
    {
        int newHealth = (int)(maxHealth * percentChange);
        SetMaxHealth(newHealth);
        ChangeHealth(newHealth);
    }

    //New function actually works properly and is pretty smart imo
    private void SetMaxHealth(int amount)
    {
        int heal = Mathf.Max(amount - maxHealth, 0);
        maxHealth = amount;
        ChangeHealth(heal);
    }

    public void ToggleInvulnerable()
    {
        if (!canInvulnerable)
            InvulnOn();
        else
            InvulnOff();
    }
    private void InvulnOn()
    {
        canInvulnerable = true;
        isInvulnerable = true;
        invulnCounter = 0;
        invulnTime = defaultInvulnTime;
    }
    private void InvulnOff()
    {
        canInvulnerable = false;
        isInvulnerable = false;
        invulnCounter = 0;
    }

    /// <summary>
    /// Enable regen with the set params
    /// </summary>
    /// <param name="_regenAmount"></param>
    /// <param name="_timeToRegen"></param>
    public void ToggleRegen(int _regenAmount, float _timeToRegen)
    {
        regen = true;
        regenAmount = _regenAmount;
        regenTime = _timeToRegen;
        regenCounter = 0;
    }

    public void ToggleRegen()
    {
        regen = !regen;
    }


    public void ChangeDefense(int amount)
    {
        SetDefense(defense + amount);
    }
    private void SetDefense(int amount)
    {
        defense = amount;
    }
```

I wish I had just spent more time working on currying functions and other functional programming stuff, but I didn't really understand it existed in the (painful.) capacity that it does until about 4 hours in. Regardless, I learned a lot from this project, and I thank you again for this class.


# **EVERYTHING UNDER THIS LINE WAS SUBMITTED AFTER THE DEADLINE**

***

I still want to post some of the currying stuff for my own use, but it was submitted late, so do with that what you will.


I got really, really close to figuring out some pretty pure functions for my hypothetical regen class inside of the two files I submitted. I'd even say that I accomplished 90% of what I was hoping to get (a function that toggled, and a function that changed).

For toggling regen on/off, this is what I did

```

//Firstly, this is inside of the Health class, and are the gets/sets for values
public object[] GetRegenParams()
        {
            object[] regenParams = { regenAmount, regenTime, canRegen };
            return regenParams;
        }

        public void SetRegenParams(object[] enteredParams) //really gross please forgive me 
        {
            regenAmount = (int)enteredParams[0];
            regenTime = (float)enteredParams[1];
            canRegen = (bool)enteredParams[2];
        }

//Function to get the regen params of any HealthController (just named Health in the example program)
Func<Health, object[]> getHealthParams = (hpObject) => hpObject.GetRegenParams();

Func<object[], int> getAmount = (objParam) => (int)objParam[0]; //Get the regenAmount param
Func<object[], float> getTime = (objParam) => (float)objParam[1];//Get the regenTime param
Func<object[], bool> getEnabled = (objParam) => (bool)objParam[2];//Get the canRegen param

//Toggle regen on and off
Func<Health, object[]> toggleRegen = (hpObject) =>
{
    object[] paramCopy = getHealthParams(hpObject);
    return createCurryRegen(getAmount(paramCopy))(getTime(paramCopy))(!getEnabled(paramCopy));
};

//Generates new param objects
Func<int, float, object[]> setRegen = (newAmount, newTime) => createCurryRegen(newAmount)(newTime)(true);
Func<int, Func<float, object[]>> setRegenCurry = (regenAmount) => (regenTime) => setRegen.CurryTwo()(regenAmount)(regenTime);

```

Finally... ALL OF THESE FUNCTIONS ARE 2/2 PURE :D! But sadly, because it's a game, that has to end at some point. I figure the best way to go about it would be to have a function in the HealthController class itself, so any changes are done by calling that function and passing in an an object[].

Here's the unclean code:

```
//Lets make a player!

Health player = new Health(5, 10f, false);

//Wait, I don't really like those values... hmmm...
//I'll just turn their regen on to start
player.SetRegenParams(toggleRegen(player));

//Now the player's regen is enabled!
//To change the actual values, there are a few ways

player.SetRegenParams(setRegenCurry(25)(15.3f));
//This would set their regen to 25hp every 15.3 seconds

Health enemy = new Health(); //Just some random default values
enemy.SetRegenParams(getHealthParams(player)); //Sets them equal to eachother by value, so changing 1 doesn't change the other




```










