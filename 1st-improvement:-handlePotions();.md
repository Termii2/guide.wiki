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

lets talk about what this function does in detail. Its pretty easy, the only hard part might be the meaning of new Date(). Date() is a wideley used concept. In [javascript](http://www.w3schools.com/jsref/jsref_obj_date.asp) and [Java](https://docs.oracle.com/javase/8/docs/api/java/util/Date.html) called Date.