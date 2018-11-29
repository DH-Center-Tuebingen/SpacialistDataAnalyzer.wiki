# Main Window
The Spacialist Data Analyzer main window as displayed below is organized into three panes:
* **Database Structure**: this pane on the left renders a tree-like, expandable view of the structure of entities in the database. Its header shows the name of the logged in user. The header also includes a button that allows reloading the database.
* **Analysis Options**: this top-right pane includes three tabs, which allow to control what kind of data is being output, what filters are defined on the data, and how properties of the output data are grouped and aggregated. In its header the pane also includes buttons to reset the analysis, and to save and load analyses to and from files, respectively.
* **Result**: this bottom-right pane shows the analysis result upon clicking the `Get Result` button. The result pane might then show a single value, a table or a geomap, depending on the analysis options.

# How to Run a Data Analysis
## Picking an Output Object
The first step when running an analysis, is deciding what kind of information shall be displayed as a result. To do so, make sure the _Output_ tab is selected in the _Analysis Options_ pane. Then click either an entity type (bold all-caps typeface in the tree) or a property of an entity type (after expanding the properties using the _Show Properties_ button) from the tree in the _Database Structure_ pane.

* After picking an entity type, the _Output_ tab will show a dropdown with options related to how the entity data shall be displayed in the _Result_ pane. Supported displays are _Table_ (display a table with entities and their properties), _Geomap_ (a map displaying the resulting entities as geometric shapes), and _Count_ (displaying the number of resulting entities)

* After picking a property, the _Output_ tab shows a dropdown with different options of aggregating the value of the property, depending on the type of property. For example, picking a property of type _Number_, the dropdown will offer to show the count, minimum, maximum, sum and mean value of the property, and a distribution of values.

Additionally, the _Output_ tab includes a checkbox labeled _Perform hierarchical analysis_, which is checked by default. When performing a hierarchical analysis, the hierarchical nesting level of the selected output object in the database structure tree is considered, and only those entities in the database that are at the same hierarchical level as the one selected in the tree will be included in the analysis. If you prefer not to run the analysis hierarchically, then all entities of the selected output object in the database will be included in the analysis regardless of their nesting level.

## Filtering the Data
After picking an output object, the data can be filtered before running the analysis. Filtering means to define conditions that decide whether a specific entity in the database shall be considered for the analysis or not.

> **Example**: when entity type `Fundstelle` was selected as the output object, you may choose to analyze only those `Fundstelle` entities that cover an area of at least 5,000 square meters. To achieve this you would define a filter on the `Geometry` property.

To define a filter, go to the _Filter_ tab in the _Analysis Options_ pane. In this tab, each defined filter covers a row in the table. To highlight a row/filter, click the row in the _Entity Type/Property_ column. Then you click any property in the _Database Structure_ tree. Depending on the type of the selected property, the row will then display dropdown boxes or textboxes in the remaining columns:
* In the _Value Transformation_ column, you can define a value transformation before the filtering is applied. For instance, if a property of type `Geometry` is selected, the transformation dropdown will offer to filter the _Geometry Type_, the _Area_ covered by the geometry, or its _WKT Representation_.
* In the _Filter Operator_ column, a dropdown offers operators that will compare the property's value to a user-defined filter value. The operators offered depend on the type of property and the value transformation selected. For instance, when selecting _Area_ transformation of a geometric property, the dropdown will offer operators allowing numeric comparisons (e.g., for equality, greater than, less than, and so forth).
* In the _Filter Value_ column you will - for most filters - see a text box, in which you define a specific value that is used to compare the property's value to by using the defined transformation and operator.

# Additional Features
* Loading a stored analysis
* Saving the current analysis
* Toggling full screen
* ...