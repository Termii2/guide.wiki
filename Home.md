The main goal in adventure land is improving your characters. You do this by farming gold, items and experience. This is best done with well working code. 

So, what can you code? you can write code for all ingame actions. targeting(), attacking(), healing(), using_skills(), moving(), upgrading(), compounding(), buying(), teleporting(), and more... 

Those are the most basic functions you want to create. In this guide, I try to cover most of them. I want you to understand how to read code and how to do things on your own. This guide is written for people who just started with adventure land - no matter how much programming experience you have. You will realize yourself how hard/easy this guide is. If it is hard to understand, you might need to learn more javascript basics somewhere else, like www.codecademy.com.

You can also paint stuff or access the working GUI. Check out [draivin]s visualization of his pathfinding-code http://i.imgur.com/klOEWpZ.png
check out the GUI from [Four] https://images-1.discordapp.net/.eJwNxsENwyAMAMBdGABX2OA02yCCSNQEI-yoj6q7t_e6j7vn6Va3mw1dAbZDi8zNq8nMrfom0s6ax6G-yAXZLJf9qt0UAi6IgTgxIVOMmCAQ0fIfMj5DRE4PuPury7v70Zv7_gAIdCLm.qBbKX5ktULcnU3ltQ5EzlfZ2_-Y

But you are not limited to writing ingame actions and painting stuff. You can also access data from the web. Like uploading/downloading stuff to your database. You could even write an android app which sends data to a webserver. If your code is reading the date from that server, it could dynamically change its behaviour, like going to a new farming spot when it reads a certain keyword in the webservers data.

You can also programm keylistener which execute certain actions if you press a certain button on your keyboard, or a certain combination of buttons.

So, can you program anything? Almost, you cant sent more than 120 server requests per second or make your character switch servers from your script. You also cant code yourself better items, but to sum it up. Everything that is not overly stressing for the server or unfair towards other player is programmable.

How to get started? every time you log into the game, there is preloaded code for beginner:

>picture<

this code helps you farm in the beginning. This code is a perfect starting point for us. We should try to improve it!

1st improvement: handlePotions();
2nd improvement: target(monsterInfo);
4rd improvement: attack(target);
5th improvement: setInterval(handler, 300);
6th improvement: putting functions into our collection.

If you were to let the code run for some time, you would realize the code is using far too many potions. we should write ourself a better
potions code. For reference, you find the code of the use_hp_or_mp() function here: https://github.com/kaansoral/adventureland/blob/master/runner_functions.js



