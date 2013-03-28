(Work in Progress)

#1. Change your Game Definition file structure
* Rename your main xml file to definition.xml (you cannot give it a specialized name anymore)
* Delete [content_types] as it is removed from OCTGN.
* definition.xml is the ONLY file allowed in the root directory of the game definition.  All other files must be moved into folders.
* delete the _rels folder (no longer needed).

#2. Change the RELS id links inside definition.xml
* Wherever you had a file/image linked through your _rels document (counters, card backs, python scripts, etc), replace the _rels ID with the filepath of the file.
* I.E. \<script src="r02" />   becomes   \<script src="scripts/actions.py" />