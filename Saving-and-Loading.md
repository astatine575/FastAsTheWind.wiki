**Overview**
  
The feature of saving and loading will allow users to save their progress and continue their game at another time. Currently saving and loading is restricted to one file in order to restrict save state spamming or death resetting abuse. The saving is done by using the BinaryFormatter to save important information relative to the play session in binary as a .dat file. The way that the game is structured currently, all important information that needs to be saved is accessible via our global variables which allows the information to span across multiple unity scenes. The save functionality is restricted to the world map, as well as loading is specific to the main menu, so if you want to load a save file you first have to exit the game back to the main menu, and you wont be allowed to save while visiting towns or in the middle of combat.  
  
**Specifics of the Process**  
  
The save and load script is structured in a way as to easily allow more global variables to be saved to the binary structure. The script is separated into two portions; Saving and Loading commands that can be called as an OnClick function of one or more Unity buttons. Each function is similar but uses the BinaryFormatter to either extract data from the .dat file or writing the information to the .dat file.  
  
The important portion of adding items to be saved is two things; first make sure that the data can be copied safely from its source(most likely from the global variable files which must persist across the different unity scenes anyway) and then that the data can be serialized into the binary format that is used to save.  
  
**Copying Data Safely**
  
The copying portion applies to both the saving and loading of the data to and form memory. In order to add information to be saved, first you must add a corresponding variable to the serializable class SaveData. This class is just a list of all the data that is going to be saved to and from memory. The reason for this is just to have a safe copy of the data that is going to be saved, and also to be sure that the data is in a serializable format before we begin saving.  
  
If the information that you're going to be saving is some basic variable such as int, float, ect then it is fine to just copy those variables into SaveData directly. For things that are more abstract such as whole class structures, then you have to declare that class, and all information inside that class, as serializable in the script containing the class. If this can't be done, then you must declare a new class as serializable that saves the relevant data from the class you want to save in a serializable way(For example Vector3 in unity is not serializable in this way, so we create a class called "SerVector3" declared as serializable and copy the floats x, y, and z from the Vector3 to SerVector3 and save that class instead, since to create the same Vector3 all we need is to give the x, y, and z to a Vector3 on instantiation.) Then just create a function call that creates your new serializable class when passed in the other class, and also a function that reverses that process for loading.    
  
When all the variables are declared in SaveData that are going to be saved, then also go into CopySaveData and copy the information from the data source to SaveData(remember to call those functions written before if class needs to be transformed into a serializable class), as well as in CopyLoadData copy the information from the SaveData that is loaded into the global destinations. 
  
After this is completed the BinaryFormater takes care of serializing or de-serializing saved or loaded information to and from the .dat file without any changes needing to be done for that function call.
  