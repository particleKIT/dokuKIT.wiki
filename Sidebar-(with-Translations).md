# Navigation (Sidebar)
The template provides two sidebar functionalities: dynamic generation from the index and static from files. We prefer the second one because it is more compatible with the translations plugin.  
At the root namespace ''/'' create a page called ''sidebar'' and put a list of links there
```
~~NOCACHE~~
  * [[start|Startseite]]
  * [[mitarbeiter|Mitarbeiter]]
  * [[pub:start|Veroefentlichungen]]
```
The template searches for a sidebar file in the current namespace: to have a translated version in the english namespace create the file ''/en/sidebar'' with
```
~~NOCACHE~~
  * [[start|Startpage]]
  * [[mitarbeiter|Members]]
  * [[pub:start|Publications]]
```
If you want the ''Veroefentlichungen'' subsections to be unfolded when visiting the ''Veroeffentlichungen'' section create the file 
''/pub/sidebar'' with
```
~~NOCACHE~~
  * [[start|Startseite]]
  * [[mitarbeiter|Mitarbeiter]]
  * [[pub:start|Veroefentlichungen]]
    * [[pub:start:diploma|Preprints]
    * [[pub:start:diploma|Diplome]
```
and similar in the english namespace...