# Mobile Lab 
## Task 1

### Introduction: 
Creating an Android Application to Sign Up with username, password, and email id. Registered user signing with username, password loads the username on the screen. User can also logout from the application when required.

### Features:
* Sign Up
* Sign In
* Displaying Username
* Logout

### Objectives:
User can sign up in to the application by entering username, password and email id. After successful sign up user will be prompted with a welcome message of his username. Logging out from application will prompt a message and then user gets logged out from the application.

### Approaches/Methods: 
* Creating Activity files for App, Login, Logout and Sign Up.
* Creating layout files for the above mentioned activity files.
* Password validation is done through parser.

### Workflow:

![AndroidManifest.xml File](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Android%20User%20Registration%20Documentation/Android%20Manifest.PNG)
### AndroidManifest.xml File

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Android%20User%20Registration%20Documentation/App.PNG)
### App.java File

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Android%20User%20Registration%20Documentation/LoginActivity.PNG)
### LoginActivity.java File

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Android%20User%20Registration%20Documentation/LogoutActivity.PNG)
### LogoutActivity.java File

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Android%20User%20Registration%20Documentation/SignUpActivity.PNG)
### SignUpActivity.java File

### OUTPUT:

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Android%20User%20Registration%20Documentation/Login%20Page.PNG)
### Login Screen

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Android%20User%20Registration%20Documentation/Signup%20Page.PNG)
### Sign up Screen with User Details for User saireddy

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Android%20User%20Registration%20Documentation/Successful%20Login%20with%20Username.PNG)
### Successful Login with displaying Username

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Android%20User%20Registration%20Documentation/My%20Application%20Page.PNG)
### My Application Screen

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Android%20User%20Registration%20Documentation/Logout.PNG)
### When Logout button is pressed User will be prompted with an Alert.

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Android%20User%20Registration%20Documentation/Login%20Page.PNG)
### After Logout User will be redirected to Login Page

### Conclusion:
An android application is created with features like Sign In, Sing Up, Displaying Username and Log Out. User can sign up with a username, password and an email id. Username gets displayed after successful login of the application. User can logout from the application when required.


## Task 2

### Introduction:
Creating an Android Chat Application used to create friends on social media platform and send messages personally or in groups. Firebase have been used as the storage platform to store the data of users, messages, notifications, friend requests, and groups.

### Features:

* Sign Up Using Email ID or Phone Number
* Sign In
* Adding and Username and Status
* Sending an Friend Request
* Accepting an Friend Request
* Creating a Group
* Sending Messages Personally or in a Group
* Logout

### Objectives:
User have to Sign up using either Email ID or phone number. After sign up process, user gets redirected to a page where user should add a username and status to their profile. User can send requests to other users who are have been signed up in this application and user also accepts requests from other users. User can also create a group and send messages to other users personally or in a group. User can also able to view if any of his friends are in online or not. Logout functionality is available when user wants to logout from the application.  

### Approaches/Methods
* Creating activity files for Chat, Chat Fragments, Contacts, Contact Fragments, Finding Friends, Group Chats, Messages, Message Adapters, Phone Login, Profile, Register, Requests Fragment, and Settings.
* Creating the layout files for above mentioned activity files. 

### Workflow:
![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Reach%20Documentation/AndroidManifest.PNG)
### AndroidManifest.XML File

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Reach%20Documentation/MainActvity.PNG)
### MainActivity.java File

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Reach%20Documentation/LoginActivity.PNG)
### LoginActivity.java File

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Reach%20Documentation/ChatActivity.PNG)
### ChatActivity.java File

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Reach%20Documentation/RegisterActivity.PNG)
### RegisterActivity.java File

### OUTPUT: 

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Reach%20Documentation/Total%20Users%20in%20App.png)
### Total No of Users Signed Up in the Application

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Reach%20Documentation/Login%20Page.png)
### Logging In with test1@gmail.com Credentials

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Reach%20Documentation/Welcome%20after%20successful%20login.png)
### Welcome screen after getting logged into the application

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Reach%20Documentation/Logged%20in%20User%20profile.png)
### User with Username and Status in the Profile Section

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Reach%20Documentation/Sending%20Requests.png)
### Sending Requests to friends

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Reach%20Documentation/Login%20as%20other%20user.png)
### Logging in with test2@gmail.com credentials

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Reach%20Documentation/Requests%20in%20Request%20Tab.png)
### Friend Requests Received to test2@gmail.com

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Reach%20Documentation/Request%20from%20User%20Raj.png)
### Accepting Raj Request to Chat

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Reach%20Documentation/Accepting%20User%20Raj%20request.png)
### Screen after accepting Raj Request to Chat

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Reach%20Documentation/Request%20from%20User%20test1.png)
### Accepting Test1 User Chat Request

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Reach%20Documentation/Chats%20Tab%20in%20user%20test2%20profle.png)
### Raj and User test1 can be found in User test2 Chats Window

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Reach%20Documentation/Groups%20tab%20in%20User%20test2.png)
### Groups in User test2

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Reach%20Documentation/Chat%20with%20User%20sai%20from%20user%20test2.png)
### Individual Chat with User Sai

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Reach%20Documentation/Group%20chats%20in%20user%20test2.png)
### Group Chat in the group named “chilax”

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Reach%20Documentation/Options%20Tab.png)
### Options Tab for finding friends, Creating a group, Settings and Logout

### Firebase:

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Reach%20Documentation/Users%20Authentication%20in%20Firebase.PNG)
### Users in Authentication Console of Firebase

![](https://github.com/saikrishnareddykatta/WebMobileSpring2020/blob/master/Mobile%20Lab/Reach%20Documentation/Sign%20In%20Method%20Authentication%20in%20Firebase.PNG)
### Sign-in methods in Authentication Console of Firebase

### Conclusion: 
An android chat application is created with features like sign up, sign in, sending requests, accepting requests, and sending messages personally and in groups and logging out from the application.

### References:
* https://developer.&roid.com/guide/
* https://youtu.be/gPqJcPtN18I

### TEAM NUMBER 4:
1. RAJASHEKAR REDDY VEMULA - CLASS ID: 25
1. KOUSHIK REDDY SAMA - CLASS ID: 21
1. SAI KRISHNA REDDY KATTA - CLASS ID: 14




