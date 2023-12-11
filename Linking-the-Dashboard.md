## **General**

Here we will go over how to link up and see a new form in the Permits Dashboard layout.

There are 3 main parts to the Dashboard:

|The Slide Control|The Tab Control| The Portals |
|-------------------------------------------|-------------------------------------------|-------------------------------------------|
|The `Slide Control` is an object that we use to determine which form's portal to be displaying to the dashboard.|The Tab Control is what the users of the Dashboard will be using often, its used for moving data from `APP` to `OUT` tables, `License` and `Address` lookups, and moving from one form to another.|The portals are an important piece of the puzzle, each portal references either an `OUT`, `APP`, or in the case of the denied notes, `TEMP` storage. These portals change based on the current selected record referenced as the `Portal Number` field in the dashboards table|
|To add a new slide to the control navigate to the `objects pane` in the layout editor. Next select the `Slide Control` once selected you can double click inside the highlighted region around the dashboard, this should pull up the `Slide Control Setup` pane press the **_+_** and exit out of it|||
|Go back to the `object panel` and go to the newly created slide called `'panel'` and click it once to highlight it then click the name of the of it to change it, you should name it: '{Form Name} Slide' ex. 'Fireplace Slide'| To Ensure that the `tab control` is always on screen make sure to have the bottom of the object be below the bottom of the `slide control`![image](https://github.com/FilemakerCOM/Incoming-Applications/assets/96560330/f5ccabdf-152e-4a5b-b87e-a471b3fa4aa6)||
