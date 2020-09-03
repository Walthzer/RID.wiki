## Basics:

The core idea of an IED from RID is that it is part of a network of from two to a great amount of nodes. Thus defusal goes beyond just the IED itself.

### The Network:

A network usually consist of, a [trigger](https://github.com/Walthzer/RID/wiki/Network-Triggers) and an [IED](https://github.com/Walthzer/RID/wiki/IED). Connected together by a [network link](https://github.com/Walthzer/RID/wiki/Network-Links), but there may by many triggers and/or IEDs in one network.

![Basic rid network](https://github.com/Walthzer/RID/blob/master/extras/assets/documentation/Basic_network.png)

In order to defuse this setup one could:
* Disconnect the trigger from the Network Link.
* Interact with the IED.
* Cut the network link.

## Disconnecting Triggers from a network.
As most triggers are quickly identified using visual clues, its is usually the first opportunity to eliminate an IED threat, as an IED with no trigger can't go off. Look at the page explaining all [triggers](https://github.com/Walthzer/RID/wiki/Network-Triggers) to see which ones can be interacted with and how.

## Interacting with an IED.
The second most obvious clue indicating an IED threat is the IED itself. RID provides a realistic mechanism of Circuit board analysis when interacting with an IED. This mini game can be quite complex at times but sometimes required to fully eliminated an IED threat. Check out the page on [IEDs](https://github.com/Walthzer/RID/wiki/IED) to understand why.

## Cutting network links
The final way of interacting with the an IED network is by searching for and cutting the buried network cables. Check out the page on the [minedetector](https://github.com/Walthzer/RID/wiki/Minedetector) to find out how to detect said cables.
If and when a cable is found it can be easily dug up and cut. Make sure you have an **ACE Entrenching tool** equipped and stand above the cable, then use this action:

![](https://github.com/Walthzer/RID/blob/master/extras/assets/documentation/Basic_digForCable.png)

After a small time reserved for digging and if you were close enough above the cable you should see this:

![](https://github.com/Walthzer/RID/blob/master/extras/assets/documentation/Basic_dirtHump.PNG)

If you have a **ACE Defusal Kit** equipped you can interact with the cable to cut it. Otherwise you could shoot the cable or use explosives. If no cable is visible inside the dirt hump, you need to get closer to the cable and dig again.

## Keep in mind:
A network can have multiple triggers, multiple IEDs and redundant cable connections. An IED threat is not fully eliminated unless the IEDs themselves are defused, taken away and destroyed in a detonation. (Currently IEDs are immune to dammage and will NOT explode unless triggered. Yes, a fix is on the way)