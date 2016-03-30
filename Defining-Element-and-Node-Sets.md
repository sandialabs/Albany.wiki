In an XML problem definition file the block association parameter specifies pairs of geometric model entity ids with strings for material property definitions.
```
<ParameterList name="Discretization">
  ...
  <Parameter name="Element Block Associations" type="TwoDArray(string)" value="2x11:{153, 303, 304, 305, 306, 307, 308, 309, 310, 311, 5, top, ball_1, ball_2, ball_3, ball_4, ball_5, ball_6, ball_7, ball_8, ball_9, bottom}"/>
  ...
</ParameterList>
```
This one-to-one pairing can be replaced with an associations file that supports one-to-many pairings of strings to geometric model entity ids. In the above example the ```ball_*```, ```top``` and ```bottom``` pairs are replaced with the following:



in a file named ```elmblocks.txt```.  

