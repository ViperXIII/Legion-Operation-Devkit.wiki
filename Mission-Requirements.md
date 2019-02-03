Quick note about mods; make sure you are only loading required mods to create the mission, no client side mods. And as a general rule of thumb. if the mod has units, it must have an ace compat mod also.


**Step one**

Place the mission modules (box 2) and playable units (box 3) on your map. You can edit what loadout each unit loads in with by right clicking the unit, selecting edit loudout - either BI virtual arsenal or ACE arsenal. 
Note: place these two groups far away from any possible action.

**Example:**

<a href="https://imgbb.com/"><img src="https://i.ibb.co/Xz5PBqN/20190203002806-1.jpg" alt="20190203002806-1" border="0"></a>

**Step two**

Place you re-spawn marker and map markers (box 6) at your desired base location. Change the name of your re-spawn location and map marker. For additional re-spawn locations copy and paste the re-spawn marker and map marker to desired location. 

<a href="https://ibb.co/Fw9801H"><img src="https://i.ibb.co/fpbrnWD/20190203003208-1.jpg" alt="20190203003208-1" border="0"></a>

**Step three**

Now you must enable re-spawn, on the top bar of the editor go to Attributes - Multiplayer, then make sure that screen look exactly like the image below. you should be changing the game mode type, min and max players, disabling AI, entering a summary, and setting the re-spawn settings. In the re-spawn drop down menu the only thing that should be checked is select respawn location. Make sure you set the re-spawn delay to at least 1 second. Don't worry about revive settings.

**What you settings should look like:**

<a href="https://ibb.co/JHN0mYx"><img src="https://i.ibb.co/WfQqGrD/20190203003744-1.jpg" alt="20190203003744-1" border="0"></a>

**Step four**

Build you base, should at least contain a main area, vic re-spawn area, and a shooting range! Use the items in box 1 as much as you would like. box 4 has your essentials; arsenal, billboard with image loaded, and a vic set to re-spawn.

- To add additional arsenals, just copy and paste the arsenals where desired. 

- Billboard can be added where you like with one of the set images provided in the mission framework (which you will be adding later). in order to add an image to the billboard, you must double click that object and scroll down to the "object specific - billboard" tab. In the box labeled "Texture #0" add the following:
```images\FORNOW.jpg```

Where the FORNOW.jpg can be changed to the file name of any of the images in Legion-Operation-Devkit\Mission Framework\images

<a href="https://ibb.co/rpzXq33"><img src="https://i.ibb.co/hd4Trcc/20190203004950-1.jpg" alt="20190203004950-1" border="0"></a>

- Adding re-spawnable vics; simply double click the quad bike in box 4, copy and paste the init line into any vic you would like to re-spawn.

<a href="https://ibb.co/KWCKnQK"><img src="https://i.ibb.co/0rPs5Ws/20190203005722-1.jpg" alt="20190203005722-1" border="0"></a>

**Make sure all vehicles you wish to re-spawn has this line in the init box**

**Step five (optional)**

Place the live feed screens (box 5)

**Step Six**

Once you have completed the step(s) in Compiling Mission page, play your mission in multiplayer and make sure everything is well!

**Step Seven**

Save and name your mission file, make sure you name you mission file "Legion Operation Server", if you have an updated version you are submitting add "v1" to the end, where 1 goes up with each version, example: "Legion Operation Server v1". Also make sure you do not have the binarize option unchecked.

<a href="https://ibb.co/MDpmj9t"><img src="https://i.ibb.co/zhbzLNB/20190203010915-1.jpg" alt="20190203010915-1" border="0"></a>




