The [beginners Code](https://github.com/Termii2/guide/blob/master/beginnersCode.js) is ok for farming in the beginning. But you most likely realized, that the beginners code will use potions like crazy. The reason is this line:

```js
use_hp_or_mp();
```

We can find the definition of that function [here:](https://github.com/kaansoral/adventureland/blob/master/runner_functions.js)

```js
var safeties=true;

function use_hp_or_mp(){
	if(safeties && mssince(last_potion)<600) return;
	var used=false;
	if(new Date()<parent.next_potion) return;
	if(character.mp/character.max_mp<0.2) parent.use('mp'),used=true; 
	else if(character.hp/character.max_hp<0.7) parent.use('hp'),used=true;
	else if(character.mp/character.max_mp<0.8) parent.use('mp'),used=true;
	else if(character.hp<character.max_hp) parent.use('hp'),used=true;
	else if(character.mp<character.max_mp) parent.use('mp'),used=true;
	if(used) last_potion=new Date();
}

function mssince(a, b) {
    if (!b) {
        b = new Date()
    }
    return b.getTime() - a.getTime()
}
```

lets talk about what use_hp_or_mp() does in detail. Its pretty easy, the only hard part might be the meaning of new Date(). 

new Date() creates a new (nameless) Object. This Object contains information about the year/month/day/hour/minute/second/millisecond it was created. There are many handy things Date allows us to do.

1. return how many milliseconds have passed since 1st January 1970.
2. subtract 2 dates from each other = subtracting the Dates milliseconds. 

lets talk about the lines in the code
```js
function use_hp_or_mp(){
	**if(safeties && mssince(last_potion)<600) return;**
	var used=false;
	if(new Date()<parent.next_potion) return;
	if(character.mp/character.max_mp<0.2) parent.use('mp'),used=true; 
	else if(character.hp/character.max_hp<0.7) parent.use('hp'),used=true;
	else if(character.mp/character.max_mp<0.8) parent.use('mp'),used=true;
	else if(character.hp<character.max_hp) parent.use('hp'),used=true;
	else if(character.mp<character.max_mp) parent.use('mp'),used=true;
	**if(used) last_potion=new Date();**
}

if(safeties && mssince(last_potion)<600) return;
...
if(used) last_potion=new Date();
```

The variable safeties is defined as true. mssince(last_potion) returns the milliseconds that have passed since the last potion we have used. If less than 600ms have passed, in other words, if we cant use a potion yet, we return. Return means we exit the function and stop anything we were doing right now.

```js
var used=false;
```
here we define a (local) variable called used. We need this to update the date of the last used potion. 

```js
if(new Date()<parent.next_potion) return;
```

parent.next_potion returns a date, a date which tells us when we can use the next potion. I said before we can subtract dates with each other, therefore its pretty obvious that we can also compare them with each other. This lane translated would be: if this moment lies before the time, where we can use another potion, quit doing anything else in this function. 

You might remember our first line, where we check if less than 600ms have passed since we used the last potion. You might ask, why we doublecheck? To be honest, I am not certain either ;). I guess the creater wanted to show 2 ways to test if we can use a potion or not.

```js
	if(character.mp/character.max_mp<0.2) parent.use('mp'),used=true; 
	else if(character.hp/character.max_hp<0.7) parent.use('hp'),used=true;
	else if(character.mp/character.max_mp<0.8) parent.use('mp'),used=true;
	else if(character.hp<character.max_hp) parent.use('hp'),used=true;
	else if(character.mp<character.max_mp) parent.use('mp'),used=true;
```

character.[variable] gives us the value of our characters variable. In this case mp=current mana, hp=current health, max_mp=maximum mana, max_hp=maximum health. 

parent.use('mp') makes us use a mana potion from our inventory. parent.use('hp') does the same, but with health potions.

This code translates: use a mp potion if your mp is below 20% OR below 80% OR below 100%. Use a hp potion if your hp is below 70% OR 100%. Obviously, we dont need to check our health or mana so many times. We will keep that in mind when writing our own Function!

Ok, we need to improve our potion function. The basic one has too many flaws. But what do we need? 

1. We want to use a healpotion if we have less than x% of our maximum health and use a mana potion if we have less than y% of our maximum mana.
2. We want to use potions ONLY if we CAN use one.
3. We want to be selfsustainable, that means we want to make sure we always have enough potions. We do this by buying a potion we will be using next.

lets tackle our first requirement.

```js
function handle_potions(percent_hp, percent_mp){
   if(character.hp / character.max_hp < percent_hp){
      parent.use('hp');
   }
   else if(character.mp / character.max_mp < percent_mp){
      parent.use('mp');
   } 
}
```

lets tackle our second requirement.

```js
function handle_potions(percent_hp, percent_mp){
   if(new Date() < parent.next_potion){
      return;
   }
   if(character.hp / character.max_hp < percent_hp){
      parent.use('hp');
   }
   else if(character.mp / character.max_mp < percent_mp){
      parent.use('mp');
   } 
}
```

lets tackle our last requirement.

```js
function handle_potions(percent_hp, percent_mp){
   if(new Date() < parent.next_potion){
      return;
   }
   if(character.hp / character.max_hp < percent_hp){
      buy('hpot0', 1);
      parent.use('hp');
   }
   else if(character.mp / character.max_mp < percent_mp){
      buy('mpot0', 1); 
      parent.use('mp');
   } 
}
```

you may find the whole code [here](https://github.com/Termii2/guide/blob/master/handlePotions.js) :)
