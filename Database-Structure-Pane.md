<img style="border: 5px solid black" align="right" width="400" title="Database Structure Pane" alt="Database Structure Pane" src="https://raw.githubusercontent.com/eScienceCenter/eScienceCenter.github.io/master/assets/SpacialistDataAnalyzer/screenshots/database-structure-pane.png">

This pane contains two parts: a header and a tree representing the nested structure of entities in the database.

## Header

The header displays the name of the logged in user and a link to log out of the tool. The header also contains a button labeled with the symbol `↻`. It can be used to [refresh the database](User-Manual#refreshing-the-database). The empty space in the header may display some some status text when working with the tool, particularly when lengthy processing is taking place. Most of the time it should however remain empty.

## Tree

The main portion of the pane is occupied by a tree-like display of the structure of entities in the database. The nesting of entity types in the tree reflects the actual nesting of entities in the database. 

> **Example**: in the screenshot, we see that there are 529 entities of type ORTE in the database at top level. As child entities of these top-level _ORTE_, there are 529 _FUNDSTELLE_ and 1 _EINZELFUND_. The _FUNDSTELLE_ entities have a total of 223 _SURVEYFLÄCHE_ child entities and 18,392 _EINZELFUND_ child entities. The _SURVEYFLÄCHE_ entities have 1,199 child entities of type _SPUR_.

By clicking the `Show Properties` button next to the entity type labels, the list of properties of the entity type fades in. Each property is listed with its label (i.e. _ID_, _Name_, _Geometry_, etc. in the screenshot) and its data type (e.g. _Integer_, _Text_, _Geometry_, etc.).

Some entity types may expose nested properties. These table properties (e.g. _Fundstelle Statistik_ and _Prospektionsfunde_ in the screenshot) have child properties, each reflecting a column of the table property.

The three columns _Output_, _Filter_, and _Aggregate_, display symbols for any row that is used in the [Analysis Options](Analysis-Options-Pane), respectively.

> **Example**: in the screenshot above, the analysis options specify to output a table (`⊞`) of _FUNDSTELLE_ entities. There is one filter (`⛛`) on each of the properties _Geometry_, _Fundobjekte_ (in table property _Prospektionsfunde_), and _Anzahl_ (also in table property _Prospektionsfunde_). The result table is grouped (`☍`) by values of property _Fundobjekte_ in table _Fundstelle Statistik_. The result table also includes a count of _FUNDSTELLE_ entities (`#`), a list of entity _Names_ (`☷`), the average of _Dichte (Ar)_ (`⌀`), and the sum of _Anzahl_ (`∑`) as aggregate properties.

The row in the tree above which the user hovers the mouse pointer is highlighted with yellow background.