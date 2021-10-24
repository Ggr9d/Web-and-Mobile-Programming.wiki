**Web and Mobile programming**

**In Class Programming 8**

As part of this ICP, we have to 
Understand the starter code given for text view, button view, and make a simple login application with the following requirements. 

a. The main activity should look as below (make suitable changes for the login app!). 

b. Create the 'Login' button on the login screen.

c. When clicked on the 'Login' button, the screen should navigate to the welcome screen if the login credentials are valid. Otherwise, the app should display an appropriate message to the user.

d. Create the 'LOGOUT' button on the welcome screen. When clicked on the 'LOGOUT' button, the screen should navigate to the login screen.

**Installations:**

As part of this task, we have installed the Java Development Kit(JDK) and Android Studio.

**Task implementation:**

**1.	AndroidManifest.xml:** This file contains the information about the metadata of Android application such as package name, main activity, and home activity.

![](https://github.com/Ggr9d/Web-and-Mobile-Programming/blob/main/ICP8/Documentation/AndroidManifest.png)
 

**2.	MainActivity.java:** This file contains the login code. Here we are calling the myLogin() function and here we are validating the cases where the username and password not empty. We have hardcoded the login credentials and if the username and the password provided is correct the login is successful. Displays the “Invalid login credentials” when user enters the incorrect details.

![](https://github.com/Ggr9d/Web-and-Mobile-Programming/blob/main/ICP8/Documentation/MainActivity1.png)

![](https://github.com/Ggr9d/Web-and-Mobile-Programming/blob/main/ICP8/Documentation/MainActivity2.png) 


**3.	HomeActivity.java:** When we press the logout button it calls to the myLogout() function and redirects to the main login page.

![](https://github.com/Ggr9d/Web-and-Mobile-Programming/blob/main/ICP8/Documentation/HomeActivity.png)

 
**4.	Activity_main code and layout:** This shows the layout of the main page of the android application and the related xml code.

![](https://github.com/Ggr9d/Web-and-Mobile-Programming/blob/main/ICP8/Documentation/activitymain%20layout.png)

![](https://github.com/Ggr9d/Web-and-Mobile-Programming/blob/main/ICP8/Documentation/activitymaincode.png)
 
 
**5.	Activity_home code and layout:** This shows the layout of the home page of the android application and the related xml code.

![](https://github.com/Ggr9d/Web-and-Mobile-Programming/blob/main/ICP8/Documentation/activityhome%20layout.png)
 
![](https://github.com/Ggr9d/Web-and-Mobile-Programming/blob/main/ICP8/Documentation/activityhome%20code.png)

 
**Output:**

Here, we have used emulator to view the output.

1.	Below is the initial screen displayed when android app is loaded.

![](https://github.com/Ggr9d/Web-and-Mobile-Programming/blob/main/ICP8/Documentation/main.png)

 
2.	Entering the login details

![](https://github.com/Ggr9d/Web-and-Mobile-Programming/blob/main/ICP8/Documentation/main%20login.png)

 
3.	Home screen after logging in

![](https://github.com/Ggr9d/Web-and-Mobile-Programming/blob/main/ICP8/Documentation/home.png)

 
4.	After hitting the logout button, we will be redirected to the main login page.

![](https://github.com/Ggr9d/Web-and-Mobile-Programming/blob/main/ICP8/Documentation/logout.png) 


5.	When we enter incorrect username and password,”Inavalid login credentials” will be displayed.

![](https://github.com/Ggr9d/Web-and-Mobile-Programming/blob/main/ICP8/Documentation/invalid%20login.png)
 

