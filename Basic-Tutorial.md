## Getting Started
To follow this tutorial, you can either use the live demo, or use a local version cloned from our GitHub repository.

When launching the visualization, you will be presented with a list of datsasets to choose from. To follow this tutorial, click-on "Yeast Gene Ontology".

![screenshot of the dataset picker. You can see a list of three options: 'Yeast Gene Ontology', '1990 Census (sample of 10k)' and '199 Census (sample of 100k)'](https://parallelhierarchies.github.io/img/choose_dataset.PNG)

After selecting the dataset, the view will be generated from the data. A toolbar is positioned on top and the actual visualization below. You can interact with both the toolbar and the visualization, but we will come to that later on.

## The View Components
Below you can see a screenshot from the visualization after selecting the Yeast Gene Ontology dataset. Let's have a look at the components of the visualization and how they are called:

![screenshot of the Parallel Hierarchies visualization. Bezier paths of various widths connect two disjoint groups of rectangles that are stacked on top of each other, each on one side of the screen. Above some widgets.](https://parallelhierarchies.github.io/img/overview.PNG)

* a) title of the dataset
* b) dropdown menu to add new dimensions
* c) add a horizontal guideline for vertical height analysis
* d) switch cursor interaction
* e) configure ribbon minimization
* f) pick a dataset
* g) reset the visualization to default values
* h) Column chart
* i) a dimension
* j) a ribbon between two neighboring dimensions1. 

## Adding/Removing Dimensions
You can now investigate the dataset. The first thing you might want to do is adding a new dimension to the visualization. To do so, click on the dropdown menu on the top of the screen that says "add dimension..." and select "Molecular Function". An instance of the "Locus" dimension will now appear on the right side of the visualziation.

You can now see the interconnections between three facets of the dataset as well as the individual values of each dimension. Move your mouse over any category to get more insights. Four things happen:

1. A tooltip appears that gives you detailed information on the highlighted category.
2. All categories sharing at least one of the items represented by the highlighted category will be rendered darker than others.
3. All ribbons that do not share any of the items will fade out.
4. All ribbons that do share items will indicate the percentage by a darker ribbon on top.

The same thing will happen if you move your mouse over any ribbon.

Now, add the dimension called "Strand". Whoops, we do not actually need that one, so let us delete it from the view. To do so, click the cross next to the name "Strand" in the header of the dimension.

## Rearranging Dimensions
We now want to exlpore how the Locus chromosomes of the Locus dimension are interconnected to both Cellular Components and Biological Processes. In order to do this, we need to rearrange the dimensions and put the Locus dimension in between the other two. Drag the "Locus" name to the left, until the Biological Process dimension switches its position and drop it in place.

You can now explore the cross-tabulation between Locus to it's neighboring dimensions.


## Drilling down and Rolling up hierarchical categories
You may have noticed the + symbols on some of the categories. These indicate hierarchies in the dataset. This is Parallel Hierarchies after all, so let's find out more about those hierarchies, shall we? Click on the rectangle of the "cell part" category of the "Cellular Component" dimension.

The visualization changes. Notice how the cell part category is now much bigger than before. It's name is rendered sideways on top of the rectangle. New categories appeared to the right of that category. We call this the drill-down operation. Now, let's drill-down further into the hierarchy of the cell part category by clicking "intracellular part" and then "cytoplasmic part". Notice how on each level, a new ancestor category appears slightly smaller than it's parent.

Notice also that we can not drill-down further into this category. We have reached a dead end. In order to get back to higher levels of hierarchy, click on any of the ancestor categories to make them the working category. We call this the roll-up operation. Roll-up the cellular part hierarchy to reach the root by clicking on the "cellular part" ancestor category.

Let us investigate the Locus dimension a bit more. Drill-down into the Locus dimension by clicking on any of the chromosome categories. Look at all those genes that are now visible. That's too many to work with, so let's reduce their numbers. Drill-down into "localization" > "establishment of localization" > "transport" on the Biological Process dimension on the right. Notice how on every level, the number of visible Genes reduces, because categories which do not share any items active on all other dimensions have a height of 0.

## Category Interaction
You will notice how some categories in the Locus dimension do not have a label. The reason for this is that Parallel Hierarchies tries to keep the view as clean as possible by hiding labels of categories that are smaller than the labels themselves. We could use the tooltip to have a look at each category individually, but that is tiresome. Instead, let's switch our interaction mode from "Dragging" to "Fisheye" in the toolbar

Now, if you move your mouse closer to the gene categories, their labels will appear. Also, Categories in a certain radius will be moved away to give more space to the ones in focus.


You are now familiar with the most important features of Parallel Hierarchies. But what do the other buttons do? Try it out for yourself or watch the [in-depth video](https://vimeo.com/281947411).