# Base Instructions
- Create your asset bundle by following the ModelReplacementAPI Unity workflow HERE: https://github.com/BunyaPineTree/LethalCompany_ModelReplacementAPI/wiki/Using-the-Unity-Workflow
- Create a new "ModelReplacementSDK > Create Project".
- In the new project, set "Assetbundle Name" to YOUR Steam64 ID
- Set each model's "Project" to the project you created.
- Set each model's "Asset Name" to the suit name you want to replace. (Ex: To replace the default orange suit you should name it "Orange suit", but to replace the hazard suit you should name it "Hazard suit".)
- Build the asset bundle and check the bundle's .Manifest to be sure all of your assets are present.
- Share your asset bundle with all players using the mod.
- Copy everyone's bundle into the "Avatars" folder inside the mod installation directory.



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

### [Example XML](https://github.com/NotAustinVT/LethalCompany_PlayerAvatarLoader/blob/main/Example%20XMLs/BlendShapeExample.xml)



# Using Dynamic Bones
### DISCLAIMER:
Dynamic Bones cannot be added to the mod's release as it is a paid unity asset. However, for those who own Dynamic Bones and wish to make use of it, the mod does support using it with some added work. [Jiggle Physics](https://github.com/naelstrof/UnityJigglePhysics) is a FREE alternative to dynamic bones that requires no setup outside of unity and is recommended over using Dynamic Bones. To those of you who are determined to use Dynamic Bones, here is how...

### What you will need:
- This mod's source code
- Visual Studio
- Dynamic Bones

### Initial Setup:
- Add a new folder to this mod's source code and name it "DynamicBoneScripts".
- Open unity and add Dynamic Bones to your project.
- In your unity project, find DynamicBone.cs and DynamicBoneCollider.cs. Copy those files into the DynamicBoneScripts folder created in the mod's source code.
- In visual studio, open this mod's source code and replace all of the solution references with ones that match your Lethal Company, BepInEx and ModelReplacementAPI installation
- Inside of this mod's BodyReplacement.cs, remove the bulk comment around "AddModelScripts()"
- Build the solution and overwrite an installed version of this mod's dll

### Applying Dynamic Bones To Your Model:
- Create an XML file that's name is your Steam64 ID inside of this mod's "Avatars" folder (this can be used alongside blendshapes).
- Structure the XML nodes as follows: root > Suitname > DynBones. (Suitname is the name of your suit without any spaces)
- Inside of DynBones, create as many nodes as you have bones that you wish to use. Name each node Bone1, Bone2, Bone3 etc...
- Inside of each Bone(X), create 9 nodes. Those nodes should be (Node / Inner text):
  - sD_boneName / Name of the bone to add movement to
  - iD_updateRate / Dynamic bone script update rate
  - fD_damping / Dynamic bone script damping
  - fD_elasticity / Dynamic bone script elasticity
  - fD_stiffness / Dynamic bone script stiffness
  - fD_inert / Dynamic bone script inert
  - fD_radius / Dynamic bone script radius
  - vD_gravity / Dynamic bone script gravity (formatted value1%/value2%/value3, where each "valueX" is replaced with the first, second and third value)
  - sD_exclude / Dynamic bone script exclude (formatted bone1%/bone2%/bone3 etc., where each "BoneX" is replaced with a bone you want to exclude from the dynamic bone's movement. Should be included but left empty if no bones are to be excluded)

### About Colliders:
DISCLAIMER: Dynamic Bone Colliders are able to be inserted but will not function in current versions of this mod. The below information is a guide on how they are to be added into the game for use in future versions (if dynamic bone support is continued).

- Inside of the Suitname node, create a ColBones node.
- Inside of Colbones, create as many nodes as you have bones that you wish to use. Name each node Bone1, Bone2, Bone3 etc...
- Inside of each Bone(X), create 6 nodes. Those nodes should be (Node / Inner text):
  - sC_boneName / Name of the bone to add a collider to
  - vC_center / Collider bone script center (formatted value1%/value2%/value3, where each "valueX" is replaced with the first, second and third value)
  - fC_radius / Collider bone script radius
  - fC_height / Collider bone script height
  - sC_direction / Collider bone script direction (accepts X, Y or Z)
  - sC_bound / Collider bone script bound (accepts Inside or Outside)

### [Example XML](https://github.com/NotAustinVT/LethalCompany_PlayerAvatarLoader/blob/main/Example%20XMLs/DynBoneExample.xml)