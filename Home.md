This page will explain how to use the plugin in-depth. There's also a video available on my youtube channel that shows how the plugin can be used in game.

# Word of Warning

Before we start it is important to note that Advanced Track is not stored in your save file. You cannot currently share the things you do with advanced track with others. This will be made possible in the future with the new save file format.

As it stands currently advanced track checks the park name to load the correct Advanced Track data. Make sure your park name is unique to avoid Advanced Track from messing with previous versions of your park, or other parks.

With those warnings out of the way, let's start with how this plugin works.

# What Advanced Track does
To use Advanced Track you need to have a good understanding of block sections, and how the order of tile elements can influence the path a tracked ride might take. To recap:
## Quick Recap on Block Sections
A block section only allows for one train to be in a certain section. A block brake, top of the lift hill or end of a station may act as the start or end of a block section. More technically, the game traverses the track backwards once a train leaves a block brake piece to look for the previous block brake to "unblock" it. You can see this behaviour by using the tile inspector, each piece has a checkbox for wether or not it is blocked.
As soon as a train enters a block brake, that block brake is set to blocked to prevent other trains from continuing into the occupied block section.
Advanced Track has the ability to block or unblock a track piece automatically.
## Quick Recap on Track Switches
As a train traverses a track, the game is constantly looking for the next track piece that the train should go over. The game simply looks for a track piece at the current height of the train.
By having multiple connected track pieces at the correct height the game has multiple valid options to take. The game will take the bottom-most (as seen in the tile inspector, not visually) track piece as the track piece to traverse next.
You can switch a track manually by switching around the order of the track pieces in the tile inspector.  Advanced Track has the ability to switch around track pieces automatically.

With Advanced Track you can set up "Sensors", essentially a selected track piece that activates as a train enters, or leaves that track piece (depending on the setting you enable when setting up the sensor). Each sensor also has an action, which can be any of the two actions that were described above. Either switching around a track piece, or blocking/unblocking a track piece as if it is a block brake.

These basic concepts can be utilized to create incredibly advanced systems like a dual loading station, a ride with trick-track, a ride that syncs up with other rides at multiple points, or a ride featuring multiple ride paths.

# Using Advanced Track
Once installed: To open the Advanced Track menu simply hold down the mouse button on the map icon when in a park. Then select "Advanced Track" to view all the currently active triggers.

At the bottom of this window you have the option to create a new trigger, you can choose from a set of triggers, and actions. Once you're happy with the action you can click "Create New" to set up the trigger.

On the next screen you will be prompted to select the location of your sensor, and the location of where to apply the action (such as switching track, or blocking/unblocking a block section). On the sensor you will have the option to choose whether or not an action happens as the train enters, or exits the sensor.
On the set block brake action you can choose whether the block section is opened or closed when the trigger is activated.

Afterwards simply click on Ok. Any changes you make are immediately saved.

From the list of triggers you can choose to edit or delete an existing trigger, additionally, you can see what the triggers are, and whether or not they are linked to a valid ride.

# Utilizing the Advanced Track
## Dual Loading Station
By far the most advanced use of Advanced Track that we will talking about today is a dual loading station. The set-up with Advanced Track is relatively easy, however, the set-up to get the ride to run is rather complex and requires your full attention.

- First, built a track with a single station. We will refer to this station as station 1, it's important to remember which station you built first in a future step.
- Next, built the second station by merging tracks before and after the first station, creating 2 parallel stations. You will need to run the ride in block sectioned mode. At the very least you will want a block brake before the two stations.
- Now we need to make sure that the two switches are set in the correct direction, otherwise, the game will not let us open the ride. We can check which way they are set by traversing the track using arrows in the track construction window. We need to switch the switch before the 2 stations to lead to station 1 when moving forwards along the track. And we need the switch after the 2 stations to lead to station 1 as well when traversing the track backwards.
- With the track switches set correctly you will be able to test the ride, which spawns the trains on the track. The trains should not move on their own now, if they do, go back to the previous step.
- Now switch the track pieces on the switch before the 2 stations around.
- Lastly, select the last block brake before the station, a train should be stopped there, and use the tile selector to uncheck "Block Brake Closes". The train should move into station 2, and after one cycle the dual loading station will be fully operational.