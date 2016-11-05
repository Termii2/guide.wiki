Another thing the beginners code is doing bad is, searching for the target we want to attack. Lets look into the code!

```js
target=get_nearest_monster({min_xp:100,max_att:120});
```

we find that function [here](https://github.com/kaansoral/adventureland/blob/master/runner_functions.js):

```js
function get_nearest_monster(args)
{
	//args:
	// max_att - max attack
	// min_xp - min XP
	// target: Only return monsters that target this "name" or player object
	// no_target: Only pick monsters that don't have any target
	// path_check: Checks if the character can move to the target
	var min_d=999999,target=null;

	if(!args) args={};
	if(args && args.target && args.target.name) args.target=args.target.name;

	for(id in parent.entities)
	{
		var current=parent.entities[id];
		if(current.type!="monster" || args.min_xp && current.xp<args.min_xp || args.max_att && current.attack>args.max_att || current.dead) continue;
		if(args.target && current.target!=args.target) continue;
		if(args.no_target && current.target && current.target!=character.name) continue;
		if(args.path_check && !can_move_to(current)) continue;
		var c_dist=parent.distance(character,current);
		if(c_dist<min_d) min_d=c_dist,target=current;
	}
	return target;
}
```

The main problem of this function is, that we cant set priorities. We can set the minimum xp that the monster should give us and the maximum attack that the monster should have, but that doesnt help us telling our bot very specific: target monster A, if monster A is not there, target monster B. 

Something like this is needed to effectively farm bossmonster. Another reason why we upgrade this method is, is to understand this method. Ok, since this method is much more bulky and much harder to read(even tough its easy), I write a method from scratch.

first, we need a name. Since we care alot about pririties, we give the function that name.

```js
get_monster_by_priority(){}```

now we should ask ourself how we can give our function the priorities it should focus on. In the beginners code, we did it this way: ```js
get_nearest_monster({min_xp:100,max_att:120});
function get_nearest_monster(args){}
```

so we give our function ONE variable which is called args. This variable contains 2 more variables. We can access them with args.min_xp and args.max_att. I like this method, so lets copy it.


```js
get_monster_by_priority({normal_m_type:"spider", boss_m_type:"pheonix"});
```

ok, calling a function like this isnt exactly beautiful. We shouldnt let our variables get so long inside of an function call. So lets define our variable elsewhere.

```js
var monster_info = {normal_m_type:"spider", boss_m_type:"pheonix"};
get_monster_by_priority(monster_info);
```

Since we are done thinking about how we want to call the function, we can work on the code in the function itself. First, we should find a way to test all monster around us. We want to check which monster are of the types we want them to be. The get_nearest_monster function has a nice way to iterate over all beeings (monster, npc, player ..) next to use, so lets copy it.

```js
var monster_info = {normal_m_type:"spider", boss_m_type:"pheonix"};
get_monster_by_priority(monster_info);
get_monster_by_priority(args){

   for(id in parent.entities){

   }
}
```

as said, this for in loop is iterating over all entities. It is checking every single beeing that is inside our targeting range(which is pretty big).
