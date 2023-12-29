# Using Custom BlendShapes
### Initial setup:
  - Create an XML file that's name is your Steam64 ID inside of this mod's "Avatars" folder.
  - Structure the XML nodes as follows: root > Suitname > BlendShapes > Default. (Suitname is the name of your suit without any spaces)
  - Inside of Default, create as many nodes as you have blendshapes that you wish to use. Name each node Blend1, Blend2, Blend3 etc...
  - Inside of each Blend(X) node set the inner text to "Index%/Value". Index should be the index of the blendshape in unity, Value should be the default value you want the blendshape to be (Ex: 0%/50, would use index 0 at value 50).

### Set Emote Values:
  - Inside of the BlendShapes node, create an Emote(X) node for each emote you want to add blendshapes to. (X) should be replaced with "1" to be used for the dance emote, or "2" for the point emote.
  - Inside of Emote(X), create as many nodes as you have blendshapes that you wish to alter. Name each node Blend1, Blend2, Blend3 etc...
  - Inside of each Blend(X) node set the inner text to "Index%/Value". Index should be the index of the blendshape in unity, Value should be the new value you want the blendshape to be when performing the emote (Ex: 0%/50, would use index 0 at value 50).
  - NOTE: to prevent errors, all blendshapes used by emotes should ALSO be in the Default node.



# Using Dynamic Bones
### DISCLAIMER:
Dynamic Bones cannot be added to the mod's release as it is a paid unity asset. However, for those who own Dynamic Bones and wish to make use of it, the mod does support using it with some added work.

### What you will need:
- This mod's source code
- Visual Studio
- Dynamic Bones