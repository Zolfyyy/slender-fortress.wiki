So you're adding bosses to your profiles.cfg file as usual, and then suddenly you realize that it's starting to get bigger and _bigger_, and before you know it the config file is so huge it's at least three-thousand lines long!

...yeah. Maybe that's too big for comfort. So how can we deal with this?

As of version **0.2.4b**, server operators are now able to separate bosses into set groups by using **profile packs**. Profile packs are simply separate config files that contain bosses that follow the same _exact_ format as your profiles.cfg file. In other words, you can define bosses in it the same way as you do in your profiles.cfg file. 

The main advantage of profile packs is that you are now able to group your bosses in a more organized way, _without_ having to sift endlessly through hundreds of entries in one single file. Through selective loading by player votes, they can also allow you to cut down download times for new players, allowing them to join the server much more quickly and play with their friends.

This page will briefly explain some ways that they can be utilized effectively. Profile packs not only help new players join the fray, but also give server operators an easier time adding and removing bosses in the long run.

Before you get started, though, I recommend that you eye over [this](https://github.com/KitRifty/slender-fortress/blob/master/addons/sourcemod/configs/sf2/profiles_packs.cfg) file here to get a general idea of how it works.

## Autoloading. How useful is it?

If a profile pack is set to autoload (defining and setting "autoload" to 1), it will always be loaded _after_ profiles.cfg, and any other profile packs that are set to load above it. If you're looking to simply spread your bosses out from the main config file and organize them in some fashion, this option is your best bet on achieving that.

Keep in mind that if you set a pack to autoload, it will _not_ appear in the endvotes as an option.

Theoretically speaking, with this option you can potentially eliminate the need for the profiles.cfg file altogether. However, for legacy support and compatibility reasons, it will still load first as it always has. 

## Voting for boss packs. How would that cut down download times?

Less bosses loaded, less download time. This also gives other bosses a greater chance to appear in the game, rather than be downloaded and the player(s) end up never getting to see it.

Check out the CVars in the _profiles_packs.cfg_ file, they have useful information on how voting can be enabled and used, whether your server runs on time or rounds.

_(page still under construction, more to come later)_