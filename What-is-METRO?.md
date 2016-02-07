For those who *didn't* read the [README.md](https://github.com/hauke96/METRO/blob/master/README.md), METRO stands for `Master of established transport railway operators` and is **a small and simple structured railway/underground/metro simulator** written in Java with the LibGDX library.

# Useful links
The articles in this list can be read in the given order to get a good overview of the game.
* [What is METRO?](https://github.com/hauke96/METRO/wiki/What-is-METRO%3F)
* [The track placing tool](https://github.com/hauke96/METRO/wiki/The-track-placing-tool)

# Game history
In the beginning, there are just some [[concentration rings|Concentration rings]] in the city. Now you have to build a railway system.<br>
First of all you need tracks that can be used by trains. Build them with the [[track placing tool|The track placing tool]]. To make things clearer, you need [[train lines|Train lines]] in order to say where trains have to drive. Use the [[line creation tool|Train line managing]] to create train lines.<br>
After building tracks, the trains need [[stations|Train station]] where they can stop at. Use the [[station placing tool|Station managing]] to build stations. These stations costs a bit and have to be placed at strategically positions.<br>
Now you need trains. Buy trains in the [[train dialog|The train dialog]] and assign a line to them. You can also change the assignment there.<br>
> **The following features aren't implemented yet!**

> After assigning a line to the train, the game will calculate the frequency for an even spread of trains over the line. This calculation will only affect the line this new train is assigned to, all other lines stay unaffected which can cause problems because of to many trains using one track.<br>
This problem can be solved by merging stations. When you build a station in the *van neumann neighborhood* of another station, these two will be merged into one station. This enables the feature of multi-track systems in a very easy way.

> More information on merged train stations in the [[stations|Train station]] page.

# Goal of the game
The goal is to earn as much money as you can and built a metro system that is as much complicated and well structured as you can.