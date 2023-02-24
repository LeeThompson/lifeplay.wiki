# Writing LPAI Scripts

## Warning

Unlike most of the rest of LifePlay, the lpai files and their usage are completely undocumented.

I've been reverse engineering and playing with them for awhile and this guide will, hopefully, let you do some interesting things.

Because of this, some the information in here is probably wrong or incomplete.

## Before We Begin

Some notes before we start:

### Location

Unlike other formats, if you create an AI folder and put lpai's in your mod's tree they will not run.  Simply put, lpai's are only run from `vin_Base/AI`.   However, the good news is you can may a new folder for your mod there and put the lpai's in them.

Here's the weird part, if your lpai's are in `vin_Base/AI/*` and are *also* in in your mod's folder, they also will **not** run.


### High Priority

You'll notice in `vin_Base/AI` there is a folder called `high_priority`.  You can put your lpai's in your own folder under that one as well.
Please note that I don't know if they are run more often there or not.


### Limited Access

Being 'behind the scenes' scripts lpai's run entirely in the background, while they use the lpscene command syntax there are some additional limitations.

* Cannot write or modify stats.
* No UI at all.


### Other Notes

As a playthrough's population of NPCs grows, AI scripts will take more and more time to run.  This can cause some in-game lag but also AI scripts will 'hit' NPCs less often.


## Debugging

Since lpai's run entirely in the background, it can make debugging a challenge, there are a couple ways to do it:

1. You can create a regular lpscene with the lpai code in it and run  that manually as a test.

2. You can use global variables in an lpai, and then write a lpscene to display the results.   This works pretty well.

## Format

The lpai format is almost identical to lpscene however, the 5 line header is not used, in it's place is:

```
Don't
Use
First
Five
Lines
```

Which is pretty clear, with the blank line after the 'header' your code should begin on line 7.

Unlike lpscene files, an actor is *always* loaded.   It is named `AI`, it will be any adult NPC that is not a creature.

You can load other actors, however, the recommended command to load an actor in an lpai is `getRelatedPersonQuick`.   

This was added for the `high_priority/so_follows` script.  It returns a very barebones Actor object.  It does not have access to stats at all, although you can get and set actor variables (actorVar).

**NOTE:** I've found you can use the other commands to load actors but I am unsure what it will do with performance and memory usage so if you use `getSpecific` and the other commands, test it a lot.

Because lpai's run in the background, they should not take much time to execute.    I would recommend avoiding loops and other conditions that the parser is slow on.   They should quickly do what they need to do and exit.

Special variables such as `HoursElapsed` and `WHEN` are also available to lpai scripts allowing you, especially with actor variables, to block it from being executed too many times for an NPC over a given time window.

**IMPORTANT:** Please note that the AI actor's stats can be read but not modified. 


## Walkthrough

Let's walkthrough one of the included AI scripts, this is `gym.lpai`.

```
Don't
Use
First
Five
Lines

    Today = AI.getActorVar(gym_today)    
    If Today == 0 && Random(30, 100) < AI:fitness
        Home = AI.getBuilding(home)
        Dest = Home.findNearbyBuilding(sports_centre)
        Until = HoursElapsed + Random(1, 3)                     
        AI.setCurrentLocation(Dest)
        AI.setUntil(Until)
        Today += 1
        AI.setActorVar(gym_today, Today)
    Endif
```

1. The actor variable `gym_today` is read and stored in `Today`
2. If `Today` is 0 and the `:fitness` stat is greater than a random number between 30 and 100, the remaining script is executed.
3. The NPC's home building is stored as `Home` and the nearest sports_center is located and stored as `Dest`
4. `Until` is set with the playthrough timer `HoursElapsed` plus a random number between 1 and 3.
5. The AI is set to be at the sports_center (`Dest`) for the next 1-3 hours.
6. Complete, the variable `Today` is incremented and stored in actor variable `gym_today` which will prevent it from running again until that variable is reset.

### Questions

1. What resets `gym_today`?  That I do not know, it might be a bug and never is reset or the core game might change it.   Nothing in any of the regular game scripts set that value other than `gym.lpai`.



## Conclusion

LifePlay, currently, only uses 17 lpai scripts.    They are all simple and seem to try to just add some immersion to the game by having NPCs move around and do things.

I highly recommend looking at them to get an idea of how they work.

However, I think they can be used to make more immersive events and even quests for players.   

-----
[[Home]] ⋅ [[Guides]]