# Intro
OCTGN games generate cards based on the info defined in [Sets](Set definition). If you would like to package real card images for your game, this is how you do it.

# Folder Structure

     + SetGuid (aka 6d0d0242-f72b-4d1e-80f4-5bc13f33724d)
     | + CardGuid.png
     | + CardGuid.png
     | + CardGuid.png
     | + CardGuid.png
     |
     + SetGuid (aka 478f47c7-28aa-4c68-acae-35339bd59060)
     | + CardGuid.png
     | + CardGuid.png
     | + CardGuid.png
     | + CardGuid.png
     |

#Packaging

In order to distribute this Card Package, you would simply zip up the folder(making sure that if you open the zip file, the folder structure is the same as above) and name it `my name.o8c`.