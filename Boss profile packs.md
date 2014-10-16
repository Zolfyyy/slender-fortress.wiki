So you're adding bosses to your profiles.cfg file as usual, and then suddenly you realize that it's starting to get bigger and _bigger_, and before you know it the config file is so huge it's at least three-thousand lines long!

...yeah. Maybe that's too big for comfort. So how can we deal with this?

As of version **0.2.4b**, server operators are now able to separate bosses into set groups by using **profile packs**. Profile packs are simply separate config files that contain bosses that follow the same _exact_ format as your profiles.cfg file. In other words, you can define bosses in it the same way as you do in your profiles.cfg file. 

The main advantage of profile packs is that you are now able to group your bosses in a more organized way, _without_ having to sift endlessly through hundreds of entries in one single file. Through selective loading by player votes, they can also allow you to cut down download times for new players, allowing them to join the server much more quickly and play with their friends!

This page will briefly explain how profile packs work in Slender Fortress, and how they can be utilized effectively. This feature will not only help new players join the fray, but also give server operators an easier time adding and removing bosses in the long-run.

Before you get started, though, I recommend that you eye over [this](https://github.com/KitRifty/slender-fortress/blob/master/addons/sourcemod/configs/sf2/profiles_packs.cfg) file here to get a general idea of how it works.

## 1. How do I make a boss pack?

If you're familiar with adding and making bosses, then it's pretty much the same thing. The only difference is that the config file has to be in a specific directory, but as far as format goes, the process is the same.

However, if you _don't_ know how to add bosses, I recommend reviewing over [this](https://github.com/KitRifty/slender-fortress/blob/master/addons/sourcemod/configs/sf2/profiles.cfg) file instead before reading on.

All profile packs should be in the _sourcemod/configs/sf2/profiles/packs_ directory. If the directories don't exist, create them. 

After that, create a .cfg file inside the directory that you would like your bosses to be in. The filename can be anything, as long as it makes sense and that you can reference it (more on this later). Then, open up your config file and start adding (or cutting and pasting from your profiles.cfg file) bosses into it as you would usually do, making sure it follows the format as before.

## 2. So how do I make the game actually use it?

In order for Slender Fortress to actually utilize the config file(s) you just created, they have to be referenced in the _profiles_packs.cfg_ file. If you looked through the file earlier, you can easily see the example format provided in the header. Follow this format as you define your packs in it, keeping in mind any warnings or other noteworthy things it mentions.

_(page still under construction, more to come later)_