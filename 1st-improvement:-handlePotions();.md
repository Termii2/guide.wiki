The beginners Code is ok for farming in the beginning. But you most likely realized, thatthe beginners code will use potions like crazy. The reason is this line:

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

lets talk about what this function does in detail. Its pretty easy, the only hard part might be the meaning of new Date(). 

new Date() creates a new (nameless) Object. This Object contains information about the year/month/day/hour/minute/second/millisecond it was created. There are many handy things Date allows us to do.
1. return how many milliseconds have passed since 1st January 1970.
2. subtract 2 dates from each other. = subtracting the milliseconds from each Date 

lets talk about the lines in the code
```js
if(safeties && mssince(last_potion)<600) return;
...
if(used) last_potion=new Date();
```

The variable safities is defined as true. mssince(last_potion) returns the milliseconds that have passed since the last potion we used. If less than 600ms have passed, in other words, if we cant use a potion yet, we return. Return means we exit the function and stop anything we were doing right now.



