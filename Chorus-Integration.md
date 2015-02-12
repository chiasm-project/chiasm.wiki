The following screenshots illustrate the current flow for creating visualizations in [OpenChorus](https://github.com/Chorus/chorus).

![ChorusScreenshot1](http://curran.github.io/images/visEditor/chorus/ChorusScreenshot1.png)
This view shows the data set view where the user can click the "visualize" button.

***

![ChorusScreenshot2](http://curran.github.io/images/visEditor/chorus/ChorusScreenshot2.png)
After clicking "visualize", these options pop up, allowing the user to specify visualization parameters before the visualization is created. After choosing parameters, the user must click "Create Chart".

***

![ChorusScreenshot3](http://curran.github.io/images/visEditor/chorus/ChorusScreenshot3.png)
After the visualization is created, the user gets this static view. The visualization types above are not clickable, and to edit parameters the user must hide the chart and create it again.

***

![ChorusScreenshot4](http://curran.github.io/images/visEditor/chorus/ChorusScreenshot4.png)
This shows the view after clicking on the heatmap icon.

***

![ChorusScreenshot5](http://curran.github.io/images/visEditor/chorus/ChorusScreenshot5.png)

This is what the heatmap looks like after creation.

***

## Mockup

![ChorusMockup](http://curran.github.io/images/visEditor/chorus/ChorusMockup.png)

This is a mockup of desired functionality:

 * Chart type is interactively selectable.
 * Parameters and filters can be tweaked while viewing the visualization.
 * Clicking "save" should save the configuration, so others can use this visualization as a starting point.

This kind of functionality can be achieved by having the Chorus user interface automatically modify the JSON configuration of the visualization runtime.