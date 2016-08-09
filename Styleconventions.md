# Styleconventions 
This article shows how to integrate (external) plugins and dokukit-functions to imitate the KIT corporate design in the best way.

## Headings
The convention is to start a page with a headsection (if necessary)
<code>
====== Headline ======
</code>
Combined with the ''useheading'' option and the dynamic sidebar this heading will be shown as pagename in the navigation and searchbar. In this place you can of course use special characters, capitals, spaces etc...

## Tables

To get a table that looks like the official KIT way, the first row has to be a single cell with title attribute (title text within two ''^''). 
Minimal example:
```
^           Table with alignment                  ^^^
|**left head**  |  **center head**  |**left head**  |
| left                |           center        | left                |
| left                |           center        | left                |
```

which should result into something like  
![KIT table example](http://fs5.directupload.net/images/160809/qyntctfa.png)  
  
A more advanced usage of tables including the hidden plugin and the sortable plugin could be this:
```
<hidden 2015>
<sortable>
|**Titel**   |**Autor**   |**URL**   |
|**Higgs Physics **   |M. Krämer (TP), M. Mühlleitner (TP) \\ KA-TP-01-2015, SFB/CPP-14-115, SLAC-PUB-16201, TTK-15-05 |[[http://de.arxiv.org/abs/arXiv:1501.06658|http://de.arxiv.org/abs/arXiv:1501.06658]] |
|**Higher-order QCD corrections to supersymmetric particle production and decay at the LHC **   |M. Krämer (TP), M. Mühlleitner (TP) \\ KA-TP-02-2015, SFB/CPP-14-114, SLAC-PUB-16200, TTK-15-04 |[[http://de.arxiv.org/abs/arXiv:1501.06655|http://de.arxiv.org/abs/arXiv:1501.06655]] |
</sortable>
</hidden>
```
  
![KIT advanced table example](http://fs5.directupload.net/images/160809/j5qmtgnz.png)  
By clicking the caption one can hide/show the table. It is sortable by every column.