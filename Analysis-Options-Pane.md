This pane is used for defining all analysis options. The options are separated into three different tabs: _Output_, _Filters_, and _Aggregates_.

In addition, there are three buttons next to the heading: One button to clear the analysis, which basically resets all analysis options, and two buttons to [save an analysis and to load a saved analysis](User-Manual#saving-and-loading-an-analysis).

## Output Tab

When the output tab is activated, you may choose the main analysis object by clicking an entity type or property in the tree in the [Database Structure Pane](Database-Structure-Pane). 

![Analysis Options Pane - Output Tab](https://github.com/eScienceCenter/eScienceCenter.github.io/blob/master/assets/SpacialistDataAnalyzer/screenshots/analysis-options-pane-output.png?raw=true)

> **Example**: In the screenshot, the user has selected entity type _Fundstelle_ as the analysis object. The resulting entities will be displayed in a table. The user has opted to perform a hierarchical analysis, which means that only those _Fundstelle_ entities, which are a direct descendant of any top-level _Orte_ entity, will be processed during analysis, and all other entities will be ignored. Note that since the [Database Structure Pane](Database-Structure-Pane) shows that there are no other nesting levels where _Fundstelle_ entities occur in the database, in this particular case the checkbox will have no effect on the result.

[Read more](User-Manual#picking-an-output-object) about picking an output object.

## Filters Tab

The filter tab shows a table, in which each row represents a filter that is applied to each entity when the analysis is run. Only those entities that match the defined filters, will be considered in the analysis.

The table of filters exposes five columns:
1. _Conjunction_: this column does not have a heading. If more than one filter is defined, each row except the first one will show a dropdown that defines how the filters are logically combined. The following options are possible:
   * `And`: An entity passes the filters only if the current filter **and** the combined filters above the current filter apply
   * `Or`: An entity passes the filters if the current filter **or** the combined filters above the current filter apply
   * `Combined With`: This option is only available if both the current filter and the filter above the current filter operate on a property of the same table property. Only entities where any row of the table property satisfies all adjacent `Combined With` filters on its child properties passes the filtering.
 
2. _Entity Type/Property_: TODO

3. _Filter Transformation_: TODO

4. _Filter Operator_: TODO

5. _Filter Value_: TODO

The checkbox below the table TODO.

![Analysis Options Pane - Filters Tab](https://github.com/eScienceCenter/eScienceCenter.github.io/blob/master/assets/SpacialistDataAnalyzer/screenshots/analysis-options-pane-filters.png?raw=true)

> **Example**: TODO

## Aggregates Tab

![Analysis Options Pane - Aggregates Tab](https://github.com/eScienceCenter/eScienceCenter.github.io/blob/master/assets/SpacialistDataAnalyzer/screenshots/analysis-options-pane-aggregates.png?raw=true)

Blah blah

> **Example**: blah blah