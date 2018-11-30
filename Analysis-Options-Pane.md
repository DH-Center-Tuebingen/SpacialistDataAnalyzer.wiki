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
 
2. _Entity Type/Property_: This column displays information about the property selected for filtering by clicking in the database tree.

3. _Filter Transformation_: Depending on the type of property selected for filtering, this column may show a dropdown box allowing to transform the property value before applying the actual filter. For example, if the property is a geometry, a transformation could determine the area covered by the geometry.

4. _Filter Operator_: Depending on the type of property and the filter transformation selected, this column offers a dropdown box containing filter operators. For instance, numeric properties will offer comparison operators, among others.

5. _Filter Value_: This is the field where you need to specify an actual value to compare the property value against using the filter operator. For some filter operators (e.g. those that merely check for existence of a property value), this column will be empty because no filter value needs to be specified. When the filter operator targets a concept from the thesaurus, the filter value will show a dropdown offering thesaurus concepts to choose from.

If at least one table property of the output object is part of the filters, then the checkbox below the table becomes active. This checkbox defines whether the table properties should be reduced to those rows that match the table property's filters when computing [aggregate values](#aggregates-tab).

![Analysis Options Pane - Filters Tab](https://github.com/eScienceCenter/eScienceCenter.github.io/blob/master/assets/SpacialistDataAnalyzer/screenshots/analysis-options-pane-filters.png?raw=true)

> **Example**: In the screenshot, four filters are defined:
> 1. _Geometry of Fundstelle_: This filter matches for _Fundstelle_ entities that cover an area of at least 20,000 square feet. Before the comparison is done, the geometry is transformed by determining its `⛶ Area`.
> 2. _Fundobjekte in Prospektionsfunde of Fundstelle_: This filter is on a column property of the table property _Prospektionsfunde_. In the database tree we see this is a property of type _single choice_. The filter looks for _Fundobjekte_ that are _Kochware_.
> 3. _Anzahl in Prospektionsfunde of Fundstelle_: This filter is on another column of the same table property, asserting that more than 10 items of _Kochware_ are present. This filter is _Combined With_ the previous filter, meaning that both filters must match in each row of the table property.
> 4. _Surveyfläche Statistik of Surveyfläche_: This filter is on a table property, asserting that the table should contain at least 30 rows, i.e. this filters for survey areas where at least 30 different objects were found. This filter makes use of the filter trasformation `☰ Number of rows`, converting the whole table to a number before applying filter operator and value. Note that this filter is not on the actual analysis object (which would be _Fundstelle_), but on child entities of type _Surveyfläche_. So this filter makes sure that only those _Fundstelle_ entities, which have at least one child entity of type _Surveyfläche_ that has at least 30 rows in its _Surveyfläche Statistik_ table property, remain in the analysis.
>
> The checkbox below the table is activated, meaning that before computing [aggregates](#aggregates-tab), the _Prospektionfunde_ table of each _Fundstelle_ is reduced to those rows that match filters 2 and 3.

## Aggregates Tab

If tabular result output was selected in the [output tab](#output-tab), the _Aggregates_ tab becomes visible, allowing grouping and aggregation. This is the last step performed during processing of the analysis, after the filters have been applied.

**Grouping** means that a column of the result table is reduced to its unique values. Grouping can be applied to multiple columns, whereas the result table is then reduced to unique combinations of all grouped properties.

**Aggregation** means that all values in a column of the result table are aggregated into one single value by applying an aggregation function. Typical aggregation functions are counting, identifying the minimum value, computing the sum of all values, and so forth, depending on the type of property.

In the resulting grouped/aggregated table, the first columns will contain the grouped properties, followed by the aggregated properties. All other properties, which are neither grouped nor aggregated, will not be shown in the resulting table.

![Analysis Options Pane - Aggregates Tab](https://github.com/eScienceCenter/eScienceCenter.github.io/blob/master/assets/SpacialistDataAnalyzer/screenshots/analysis-options-pane-aggregates.png?raw=true)

> **Example**: in the screenshot, we have one grouped property and four aggregate properties:
> * The _Fundobjekte_ property was selected for grouping. This means that the first row of the result table will contain all distinct values of this property in entities that match the filters. 
> * As the first aggregate property we see that _ID_ values are aggregated using `# Count` for each group. The _ID_ property, which every entity has by default, is a unique number. This property therefore serves well to perform counting of entities. 
> * The _Name_ property is aggregated by `☷ List of entities`, which means that this column will show a list of buttons that allow the user to inspect all entity details for each group.
> * The _Anzahl_ property of the _Fundstelle Statistik_ table property is aggregated by calculating a `∑ Sum of values` for each group.
> * Finally, the _Dichte (Ar)_ property of this table property is aggregated by calculating its `⌀ Mean value` for each group.

See an example of the resulting table for the settings in the above screenshots in the [Result Pane](Result-Pane) description.