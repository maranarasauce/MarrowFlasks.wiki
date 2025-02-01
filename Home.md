Welcome to the Flasks Wiki. This is a public resource containing usage documentation for Flasks.

If you're looking for the MarrowSDK wiki, you can find it [here](https://github.com/StressLevelZero/MarrowSDK/wiki).

### Requirements
***
- Unity Version `2021.3.16f1`
- Only SLZ-URP compatible shaders will render properly
- Basic Unity Knowledge
- Basic C# Knowledge

### Flasks Setup
***
1. Set up the MarrowSDK in Unity as explained in the [original MarrowSDK wiki](https://github.com/StressLevelZero/MarrowSDK/wiki/#project-setup).
2. Import the required Package using the Package Manager. 
 i. Window → Package Manager. In the upper-left corner, Select `+` → `Add package from git URL...` the following link:  
  `https://github.com/maranarasauce/MarrowFlasks.git` 

### Flask Creation
***
## Creating an Elixir
A Flask has Elixirs that are held within it, describing the code that gets compiled into the Flask. To create an Elixir, you first need to create a script. Once you have created the script, add the `Elixir` attribute above the class definition of the script.   

 For example:
```csharp
[Elixir]
public class Example : MonoBehaviour
{ ... }
```

An Elixir can have public fields that are transferred into the game, but keep in mind that there are some fields that won’t transfer properly, such as local references to other Elixirs that may be injected before your Elixir is injected. The following types are known to work as fields:
- Bools
- Ints
- Floats
- Vectors
- Enums
- Strings
- Transforms
- GameObjets
- Unity Components
- Array/List versions of all of the above  

**A quirk of field injection is that the `[SerializeField]` attribute does not work. In order for a field to be exposed and transferred into the game, you must use the `public` modifier.**

## Understanding Flasks
To understand what a Flask is, use the other Crates that the Marrow SDK has as a point of comparison. A Level Crate references a Scene asset, a Spawnable Crate references a Prefab asset, and the Flask references its Elixirs and Ingredients. The Elixirs are the functional scripts within a Flask, and the Ingredients are required to make the Elixirs function.

## Creating a Flask
To create a Flask, go to the inspector of the Pallet you want to create a Flask within. Go to New Datacard → Flask. A new creation wizard will pop up. Enter in the Title and Description for your Flask and click Create at the bottom of the window. The rest of the fields should not be touched. 

Navigate to the inspector of the Flask you have just created. Here you will find the two major parts of a Flask.

The Flask has two important elements: Elixirs and Ingredients.  
  Elixirs are the code loaded into the game during runtime, and Ingredients are what the Elixirs referenced when being stirred.
If you would like to add any more Elixirs, you can drag the script from the Project window into the `Drop Elixirs Here to Add` field in the Flask inspector or press `Add All from Open Scenes` to add any Elixirs from the scene that have not been included in the Flask.  

## Taste Testing
To test the Flask’s stability before packing it into a pallet, click `Taste Test Flask` in the Flask inspector's Debugging section. It will compile all Elixirs from the Flask, and open the compiled compiled directory once completed.  
If no errors are found, the Flask can be safely packed into a pallet and dragged into the Mods folder like any other pallet mod. This is done automatically when you pack a Pallet, but if you only want to compile the Flask you can click `Pack Flask into Pallet` in the Flask inspector's Debugging section.
