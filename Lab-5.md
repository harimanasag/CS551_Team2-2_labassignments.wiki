**Team member 1**
> Name : Hari Manasa Ganganagunta

> Class Id : 5

> Mail-id : hgq2v@mail.umkc.edu

> Professor : Yung Yung Lee

**Team member 2**
> Name : Sree Naga Sayana

> Class Id : 33

> Mail-id : ssmbg@mail.umkc.edu

> Professor : Yung Yung Lee

MyGithub

This Repository is created for the fulfillment of course: Advanced Software Engineering CS-5551 Lab tutorials

**Task for Lab 5:**  
Complete the following using MEAN stack:                                           
Create a client-server application having

**1.Login and Registration Pages**                                                                                                                 
**2.Database**                                                 
  Create MongoDB collections related to your project. For example: storing user details/results etc. to demonstrate create/update/delete operations                                                      
**3.Home page**                                                                                                           
  Use custom REST services for CRUD operation in MongoDB for one of the use casesrelated to your project                  
**4.Node Module**                                                                                                              
  Use at least one useful node module related to your project                             


***

**Task 1:**                             
Login and Registration Pages.

Created a login and registration page successfully. Once the data is entered in the registration page (satisfying all the conditions like email should consist of @ and . password and confirm password must match), the data is stored in mlab account under userCredentials.

Please find the screen shots below:                                      
![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/login%20page.PNG)

![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/registration%20page.PNG)

Once the registration is successful the following popup displays and the page is navigated to login page
![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/registration%20successful.PNG)

User details are stored in mLab account.                                                
Please find the screen shot below:                                                                             
![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/mlab%20user%20credentials.PNG)

Code Snippet:

`mongoose.connect(url,function(err,db){
    console.log('connected');
});`

`registerUser : function(formData){
      return $http.post('/UserRoute/addNewUser',formData);
    },`

`$scope.login = function(loginForm){
    localStorage.setItem('myVal',true);
    console.log(loginForm);
    
    if(loginForm == undefined){
      $scope.errorMessage = "Inavlid Email ID or Password";
    }else{
      mainService.checkCredentials(loginForm).success(function(data){
        console.log(data);
        if(loginForm.eMail == data.eMail && loginForm.pwd == data.pwd){
          document.getElementsByClassName('navStyle')[0].style.display="block";
          $location.path("/homepage");
        }else{
          $scope.errorMessage = "Inavlid Email ID or Password";
        }
      });
    }
  }`


***

**Task 2**                                                                       
Database:                                                                    
**Create MongoDB collections related to your project. For example: storing user details/results etc. to demonstrate create/update/delete operations**

Created a account in mLab and generated a sandbox in which created two collection naming userCredentials and recipedetails.                                                             

Please find the screen shots below:                                                               
![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/mlab%20deployment.PNG)

![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/mlab%20collections.PNG)

Once the details are added from the home page, the data is saved in the recipeDetails.                                 
Please find the screen shot below:                                   
![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/mlab%20recipedetails.PNG)

Below screen shot represents the user data stored once entered in the registration page.                
![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/mlab%20user%20credentials.PNG)


***

**Task 3**                                                                  
Home page:                                                                           
**Use custom REST services for CRUD operation in MongoDB for one of the use casesrelated to your project**     

We have used adamam recipe API related to our peoject and performed CRUD operations respectively.

Please find the screen shots below:                                
**Home Page:**                                                                         
![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/homepage.PNG)

Add any recipe name name under the Add Recipe to DB.                                   
![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/add.PNG)  

On click ADD button following popup appears and the data is inserted into Mlab.
![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/Add%20popup.PNG)                      

Data is stored into the recipeDetails collections as displayed below:
![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/mlab%20recipedetails.PNG)

Once the data is stored in the data base we can retrieve the data i.e, recipe details ( only the once added into the database)                                                                       
Please find the screen shot below:                                                 
![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/Fetch%20data.PNG)

If the entered recipe name is not matched with the stored name then the following popup appears.
![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/delete%20error.PNG)

Final option is deleting the data from the database. Once the recipe name is entered in the text box below Delete recipe from DB and on click of Delete the button the data is deleted from the data base and the folowing popup appears.
![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/delete.PNG)

![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/Delete%20popup.PNG)

If there is a mismatch in the recipe name then the following popup appears.                                     
![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/delete%20error.PNG)

On running the application through command prompt as `node app.js` application is listening to http://localhost:3000
Please find the screenshot below:                                                                           
![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/cmd%20output.PNG)

***

**Task 4:**                                                              
Node Module:                                                                                                                                                           
**Use at least one useful node module related to your project**                                                                                         
![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/install%20paypal.PNG) 

We have implemented PayPal for payment gateway for purchase of recipe book.                                     
![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/homepage.PNG)

On click on Buy now for $25, the page is directed to paypal page.                                              
![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/papypoal%20successful%20login.PNG)

On click of continue and successful login credentials the below success page is displayed.
![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/paypal%20sucess%20html.PNG)

If any error occured during transaction the following page is displayed.
![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/err.PNG)

On click of Back to home button, page is navigated to login page.

Adding the screenshots of developers.paypal account Creation and credentials.                                                                             

![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/paypal%20generated%20api.PNG)

![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/paypal%20sandbox.PNG)

![](https://github.com/harimanasag/CS551_Team2-2_labassignments/blob/master/Lab%205/Documentation/initial%20sandbox%20screen.PNG)


***


**Responsibilities**                                                                                     
Team member 1: Worked on Requirements 1, 3            
Team member 2: Worked on Requirements 2, 4                 
                                                               
**References:**                                         
ICP 8                                             
ICP 9                                                                       
https://www.youtube.com/watch?v=7k03jobKGXM