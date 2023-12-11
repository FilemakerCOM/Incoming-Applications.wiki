## **General**

The core aspect of this database is the ability to quickly and easily build a new form. So in this section I will explain the steps you need to take to build a new application that you can later connect up a Form website up to later, we will be using `Formstack` for our solution.

## **Tables**

To get started we need to build a new table, the name of the tables are **very important** so make sure to follow along.

![image](https://github.com/FilemakerCOM/Incoming-Applications/assets/96560330/6f07fcb2-eb37-428d-9705-fa59a409ab43)

This is the naming scheme that you will need to follow, first we build our application table `APP` so we will need to start the table name with 'App'
followed by what we want our form to be, keep it short and concise, something like `Building` so our new table name will be _'App Building'_. The `APP` table will store all the data that would be coming in from the form, along with some base data. For now you can delete all the auto-generated fields that FM (FileMaker) provides.

We will also be needing an Outgoing table `OUT` which we will named 'Out Building' the prefix _'Out'_ is required along with the form name that we decided earlier. This table will be storing the data that is unique to that table, so for example each form has an Applicant Name so that is not unique and thus the Out table does not require it. Fields like that are stored away in a table called 'Per App Temp Storage' or `TEMP` we will call those field types a common field or common data.

## **Fields**

Now that we have our basic tables we can get started on the fields that will populate the tables. We can first start in the App table to start with the required fields.

We will be using by default these 4 fields: 

![image](https://github.com/FilemakerCOM/Incoming-Applications/assets/96560330/11bd52a0-cd7d-436d-9d57-fa31f75653e4)

You can recreate these fields in your new table or you can go to one of the already working `APP` tables to copy and paste them. Now that we have the starter 4 fields we can start to populate this table, first go look at one of the working `APP` tables and copy and paste all of the fields that you will be needing in the new Form. Every form has Applicants, so please copy and paste the Applicant Name, Email, and Phone along with any other fields that you think are the same in your new form. Once you have done this you will need to make new fields for all the data that is transferring over from the form site. 

At this point you should have a table that looks something like this:

![image](https://github.com/FilemakerCOM/Incoming-Applications/assets/96560330/65364a3d-3e6b-4f84-a692-59ee9f2cbe64)

Lets create the Out table's fields now, copy and paste the `ApplicationID` from one of the other `OUT` tables. The `OUT` tables are unique, the purpose that they serve is to store the data that will end up in `Permits DB`. But, the key difference is we only make fields in the `OUT` table that are only for that form. For example, on the Fireplace Application we have quite a lot of fields, but all of them except one field will be used in other forms. So we only have one new field in the `OUT` table for fireplace, make sure to name the corresponding fields the same way, if you have a field in `APP` called 'New Gasline' and it is unique to the form, ensure that the name of it in the `OUT` table is also 'New Gasline'.

![image](https://github.com/FilemakerCOM/Incoming-Applications/assets/96560330/86d1fbe3-ab55-4e88-9fff-38c0d9110fbe)
see that your ApplicationID field is the exact same as this one.

## **Layouts**

To allow the scripts that are in place to move around our data we need to keep a naming scheme to our layouts, luckily we only need to create a few new layouts.

Create 2 new layouts both in the developer folder.

![image](https://github.com/FilemakerCOM/Incoming-Applications/assets/96560330/cc5b4323-52b7-4f59-908a-5da6f66bc45a)

Create a 'Dev App {Name}', `DEV APP`, and a 'Dev Out {Name}' `DEV OUT`, layout and put them in their respective folders. These layouts should also have the databases of their respective tables linked, so `DEV APP` should be associated with the `APP` table and vise versa for the `OUT` table. The `'DEV'` in the layout names implicate that it is a layout that a normal user should not use, but otherwise it is needed for the scripts to work.

Please put all the fields that you have created in the layouts for both of the new layouts, something like this:

![image](https://github.com/FilemakerCOM/Incoming-Applications/assets/96560330/37c70c45-6ebc-4ed7-8f13-d76667560db5)

## **Next Steps**

This concludes how to build the tables and layouts for your new form, please continue to

[Linking a new form to the Dashboard](https://github.com/FilemakerCOM/Incoming-Applications/wiki/Linking-the-Dashboard)



