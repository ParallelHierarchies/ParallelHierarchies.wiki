## Import into experimental version
The quickest way to use your own data is to use the experimental version data import feature. First, visit the [website](https://parallelhierarchies.github.io/demo/experimental.html)and click the "Use your own Dataset" option.

1. Click the "Choose File" button and pick the CSV file from your disk (make sure the data in your CSV file meets the requirements).
2. In the "Aggregate Dimension" field, enter the exact name of the dimension that contains numerical values, which will be aggregated and represented by ribbon and category heights.
3. The last step is to define the hierarchies in your data one-by-one. In the "Label" field, choose any string that will be the name of the hierarchical dimension. Assuming your data is structured according to the requirements, enter the exact names of the dimensions making up a hierarchy, seperating each level by a comma. For example, if your hierarchy is "country" > "state" > "region" > "city" > "street", enter "country, state, region, city, street".

5. Afterwards, click the "add" button to store the hierarchy.
6. When you have stored all hierarchies in the list, click the "Start" button to launch the application with your own dataset.

![](https://parallelhierarchies.github.io/img/custom_dataset.PNG)

## Using your own schema
This assumes you have a CSV file with your items and a JSON file containting you schema in accordance with the requirements and a local clone of the github project ready to go.

1. In the project directory, open src/app.js in a text editor or IDE.
2. In the CONFIGURATIONS object, create a new property of type object with any name you like. This name will be used in the dropdown list when launching the application.
3. Assign the schemaURI and itemsURI properties to it, so that your entry looks something like this:
```
'myCustomDataset': { 
    schemaURI: './link/to/schema.json', 
    itemsURI: './link/to/items.csv' 
}
```

4. In the "index.html" file, add a new line right after line 59 that looks similar to this one:

```
<li>
    <button class="preset" value="myCustomDataset"> 
        <i class="material-icons">folder_open</i> 
        My Custom Dataset 
    </button>
</li>
```

5. Launch the application and visit [localhost:8080](http://localhost:8080).
6. Choose your own dataset from the list.

![](https://parallelhierarchies.github.io/img/custom_schema.PNG)

