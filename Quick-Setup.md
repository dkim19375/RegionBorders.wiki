# Quick Setup
First install the plugin - it supports 1.8 - 1.16!
Then go in game, and create an area of where you want your region to be.
Go to a corner and do `/regionborders create Land pos1` (you can also use `/rb` instead of `/regionborders`) to set the first position/corner.

![](https://i.imgur.com/6TnD8Ol.png)

Then go to the opposite corner and do `/regionborders create Land pos2` (Note that the vertical height matters, so if your pos1 was on the ground, make sure to be in the air for pos2!)

![](https://i.imgur.com/zukQJ2w.png)

Then, you will see a message that says that you created a region! By default, the region won't do anything; we'll have to create some actions.
First, we'll make a welcome message using the minecraft Title system.
Run the command: `/regionborders actions Land add enter title &aWelcome!%newline%&bEnjoy the stone platform!`.
This will create a **title** action that activates when we **enter** the **Land** region. the %newline% separates the title and subtitle, and now, if we enter the region, you'll see this:

![](https://i.imgur.com/z2xerXx.png)

Now, everyone who comes on our stone platform will be welcomed 🥰.
However, there are more actions that you can do - if you do `/regionborders listactions`, you can see the available actions (feel free to suggest some in the discord server!): 

![](https://i.imgur.com/ASkeYiJ.png)
![](https://i.imgur.com/Ge47Kl2.png)

Next, let's make it so that the player will be launched up into the air once they leave the region.
To do this, we'll use the command: `/regionborders actions Land add leave launch UP 1.5`
This will create a **launch** action that activates when we **leave** the **Land** region. UP is the direction, and 1.5 is the multiplier.
This is what your region should be like now:

[![](https://cdn-cf-east.streamable.com/image/33ubyj.jpg?Expires=1628354940&Signature=YelKgWB8NRgCVNVSfCGth9uhh04bdgQBX109Ny5qQz3JK4QBsfsvFsKGtwpaOFzf6m7ZhXcdWvz6g0MHPGgyLofhIii62W0mNBAiRmMztFD1vACBKX2c-S0ZRdo~X4gF4oC0utj2XHgYGxSvcpEDf6cCb8zgAT8twv6drn7sthd5ohY9XD0EwNYWp66ZDqHInsjMKof5Oh17gTWT0geQjSBwkvjc4uiryv8~tVD9k30yD8SSg34Nn5KoPTLWj3TYWLu2bOsFNmzGiGykFU7JP6Ysm8bkej~Hv6ezRstdv5pR6PNkWIHBLhD09OuT4cTDpQivZj7I9WzAHxix-JBZng__&Key-Pair-Id=APKAIEYUVEN4EVB2OKEQ?height=540)](https://streamable.com/33ubyj "")

That's it! Check out the [Commands and Permissions page](https://github.com/dkim19375/RegionBorders/wiki/Commands-and-Permissions) or the [Tips](https://github.com/dkim19375/RegionBorders/wiki/Tips) page!