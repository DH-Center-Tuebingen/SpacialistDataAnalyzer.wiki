This pane is used for defining all analysis options. The options are separated into three different tabs: _Output_, _Filters_, and _Aggregates_.

In addition, there are three buttons next to the heading: One button to clear the analysis, which basically resets all analysis options, and two buttons to [save an analysis and to load a saved analysis](User-Manual#saving-and-loading-an-analysis).

## Output Tab
When the output tab is activated, you may choose the main analysis object by clicking an entity type or property in the tree in the [Database Structure Pane](Database-Structure-Pane). 

> **Example**: In the screenshot, the user has selected entity type _Fundstelle_ as the analysis object. The resulting entities will be displayed in a table. The user has opted to perform a hierarchical analysis, which means that only those _Fundstelle_ entities, which are a direct descendant of any top-level _Orte_ entity, will be processed during analysis, and all other entities will be ignored. Note that since the [Database Structure Pane](Database-Structure-Pane) shows that there are no other nesting levels where _Fundstelle_ entities occur in the database, in this particular case the checkbox will have no effect on the result.

[Read more](User-Manual#picking-an-output-object) about picking an output object.

## Filters Tab

## Aggregates Tab