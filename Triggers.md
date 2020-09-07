* [Tripwire](#tripwire)
* [Pressure plate](#pressure-plate)
* [Detonator box](#detonator-box)
* [Vibration](#vibration)


# Tripwire
![](https://github.com/Walthzer/RID/blob/master/extras/assets/documentation/Triggers_tripwire.png)

A tripwire is an extremely simple trigger. Its nothing more than a string of wire, attached on both ends to some object. On one of the sides a small control box is attached that reacts to a touch on the tripwire and connects to the RID network. (Note that a tripwire consist of many 1 meter segments, keep this in mind when creating longer tripwires)

### Tools required for defusal: 
**None**

### Defusal:
Interact with the black box visible and select the **Detach wires** action.

# Pressure plate
![](https://github.com/Walthzer/RID/blob/master/extras/assets/documentation/Triggers_pressureplate.png)

A Pressure Plate is a rather more complex trigger. It calculates the weight on top of it and, if it exceeds a certain threshold, will trigger. This threshold is normally set at the weight of the average soldier, but can be anything. The pressure plate itself can be any ground decal.

### Tools required for defusal: 
**None**

### Defusal:
Currently, pressure plates can not be defused at the plate position. Cutting the network links between the plate and other network nodes is the only possible way of defusal.

# Detonator box
![](https://github.com/Walthzer/RID/blob/master/extras/assets/documentation/Triggers_detonatorbox.png)

A detonator box is a simple device that trigger when interacted with. 

### Tools required for defusal: 
**None**

### Defusal:
Interact with the detonator box and select the **Detach wires** action.

# Vibration
![](https://github.com/Walthzer/RID/blob/master/extras/assets/documentation/Triggers_vibration.png)

The vibration trigger is the most complex trigger mechanism currently implemented. It is the only internal trigger available for use in IEDs as well. the vibration detector works by calculation the 'vibrations' of all objects in a 25 meter radius around it. This is done by taking their movement speed and mass and using these to calculate a 'vibration' amount. To this we then apply a decay measure based on distance from center. Note that explosions and bullet impacts currently do NOT generate vibrations. All created vibrations (adjusted for decay) are then added up and checked against a hard coded threshold. 

An EOD tech could be crawling up to an IED to defuse and be completely fine, until a second man walks past a couple meters back and pushes the vibrations past the detonation threshold.

### Tools required for defusal: 
**ACE Defusal Kit** or **None**
### Defusal:
As the vibration detector can be standalone or integrated into and IED its has two separate ways of defusing.

*IED: If a vibration trigger is integrated into an IED, defusing the IED will disable the trigger as well.

*Standalone: Simply interact with the black box and select the **Detach wires** action.
