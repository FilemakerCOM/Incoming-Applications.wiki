## **General**

Here we will go over how to link up and see a new form in the Permits Dashboard layout.
![image](https://github.com/FilemakerCOM/Incoming-Applications/assets/96560330/f9e37433-0969-468c-97a4-84dbf1c142e2)
This is the dashboard's objects, there are 3 main parts to it:

|The Slide Control|The Tab Control| The Portals |
|-------------------------------------------|-------------------------------------------|-------------------------------------------|
|The `Slide Control` is an object that we use to determine which form's portal to be displaying to the dashboard.|The Tab Control is what the users of the Dashboard will be using often, its used for moving data from `APP` to `OUT` tables, `License` and `Address` lookups, and moving from one form to another.|The portals are an important piece of the puzzle, each portal references either an `OUT`, `APP`, or in the case of the denied notes, `TEMP` storage. These portals change based on the current selected record referenced as the `Portal Number` field in the dashboards table|
||||
||||
