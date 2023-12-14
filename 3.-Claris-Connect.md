
## **General**
`Claris Connect` is a key component for connecting the FM server to the form site that you are using. For us with `Formstack`, the utility that `Claris Connect` provides in tangent with `Formstack` is extremely useful.  navigate to the [Claris Connect Login](https://connect.claris.com/login) and sign in to continue.

### **Flows**
`Claris Connect` operates in flows, the way that it works is you take a `trigger`, for example, a form getting submitted. Then you use `steps` to do something with that trigger, so for example the trigger of our `flow` is the form being completed, and the step we will then take is creating a record in our database `Incoming Applications`.

### **Getting Started**
Once you have logged into the `Claris Connect` dashboard,
navigate to the `'Formstack to Filemaker'` project. Once inside you need to create a new project, name it what your form name is. 

### **Connection**
Create a new `Formstack` trigger, you will probably have to log into `Formstack` after you login, select the form that you are using. Then make the first step of the trigger be `Claris Filemaker Server`,  press  'Create Record',  you will also have to log in for this. Use the `Filemaker` server domain, your username, password, and then the database we are working in, in our case `'Incoming Applications'`. 
Set the layout to be the `DEV APP` layout that you made for your form.

### **Mapping** 
To get creating records with data you need to map together the fields from the form and the fields in the database. What you will do is in the `Create Record` step go to the field that you want to map, press the three lines with the plus icon to the right, and click the step data 'Formstack', select the field in your Formstack form. Just like that it should be connected! Leave the `ApplicationID`, `TimeSubmitted`,  and `ApplicationStatus` all blank for they are auto fields.

Your Claris Connect should look like this.

![image](https://github.com/FilemakerCOM/Incoming-Applications/assets/96560330/82dc98e6-749e-4e8e-b020-210cff079f56)

After its done save it and turn the flow on. Then submit a test application and it should pop up in the `Permits Dashboard` layout as well as the `DEV APP`layout.

## **Next Steps**