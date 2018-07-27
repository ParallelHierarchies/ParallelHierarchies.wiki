## CSV file
Let's assume, you want to represent the following hierarchical dimension in _Parallel Hierarchies_:

![](https://parallelhierarchies.github.io/img/hierarchy_example.PNG)

This is an easy task to do in JSON, since we can place objects inside other objects, creating a tree structure. In CSV files on the other hand, we need to flatten the hierarchy.

The first thing we need to do is find the longest path in our hierarchy. In our example, it's the path
```
"Dimension A" > "Category A4" > "Category A4.1" > "Categry A4.1.1" or "Category A4.1.2"
```
We then need to get the length of that path, excluding the root, which in our case means it is 3. So for every item, instead of just storing the value for Dimension A, we need to store the path along the hierarchy to this category as seperate fields in the data. We also need to make sure to store deeper levels as empty.

### Example

```
{
  "dimension A": "category A4.1.2",
  "value": 100
}
```
We need to convert it to the following: 
```
{
    "dimensionA_Level0": "category A4",
    "dimensionA_Level1": "category A4.1",
    "dimensionA_Level2": "category A4.1.2",
    "value": 100
}
```
Respectively, the item 
```
{
    "dimension A": "category A1.2",
    "value": 40
}

```
has to be converted into 
```
{
    "dimensionA_Level0": "category A1",
    "dimensionA_Level1": "category A1.2",
    "dimensionA_Level2": "",
    "value": 40
}
```
Therefore, our CSV file containing those two items in the end would look like this:
```
dimensionA_Level0,dimensionA_Level1,dimensionA_Level2,value
category A4,category A4.1,category A4.1.2,100
category A1,category A1.2,,40
```

## JSON file
In addition to that we need to tell Parallel Hierarchies how the levels of our hierarchical dimensions are named, as well as some other metadata. We do this in a seperate JSON file with the following structure: 

```
{
    "title": {string}, // name of our dataset
    "unit": {string}, // name of the unit our data ($, km, kg, people,...)
    "timestamps": {Array of strings}, // list of dimensions with quantitative data

    "hierarchies": [
        { // one object per hierarchy
            "label": {string}, // name for our hierarchical data
            "levels": {Array of strings} // ordered list of dimension levels
        }
    ]
}
```
### Example
Following our example from the CSV file above, we would need to create a file looking like this: 

```
{
    "title": "Example Dataset",
    "unit": "meters",
    "timestamps": ["value"],

    "hierarchies": [
        {
            "label": "Hierarchy A",
            "levels": ["dimensionA_Level0", "dimensionA_Level1", "dimensionA_Level2"]
        }
    ]
}
```
Both the CSV and the JSON file are then passed to an instace of `ParallelHierarchies `(example in the `src/app.js`)