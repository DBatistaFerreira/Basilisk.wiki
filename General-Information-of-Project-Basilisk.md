# What We Are Using

## Accounts
- GitHub
- IntelliJ (Concordia Student Email to Get Professional)
- Discord 

## Programs
- IntelliJ (Great IDE) 

## Java Version
- Java 11

# Project Members and Information

## 1 - Daniel Batista-Ferreira
* Role: Team Lead
* GitHub: Pwnagebird

## 2 - Jake Bedard
* Role: Tech Lead
* GitHub: Clearedkinkajou 

## 3 - Cristian Aldea
* Role: QA/General Developer 
* GitHub: TheGreatMarkus

## 4 - Gregory Cao
* Role: Back End Developer 
* GitHub: CaoGreg

## 5 - Cong Vinh Vu
* Role: Front End Developer 
* GitHub: Cvu1998

## 6 - Michael Shuhaibar
* Role: QA/General Developer 
* GitHub: Cottonswab

## 7 - Nick Eliopoulos
* Role: Back End Developer 
* GitHub: Debnam

## 8 - Najim Ghafourzadeh
* Role: Front End Developer 
* GitHub:  najimgh

## 9 - Michael Teolis
* Role: Back End Developer 
* GitHub: mteolis

## 10 - Luigi Besani Urena
* Role: Front End Developer 
* GitHub:

# Project Requirements 

## Mandatory Requirements
* Twitter like
* Posting Tweets
* "Like" a tweet
* Follow a user

## Extra Requirements
...
...
...

# Project Technical Information
## Built On Maven
* Apache Maven is a software project management and comprehension tool. Based on the concept of a project object model (POM), Maven can manage a project's build, reporting and documentation from a central piece of information
* Dependency Manager 

## Built with Spring Initializer
* To initialize the beginning of our project
* Will initialize our POM.xml file.

## Programmed in Java with IntelliJ
* Great IDE for Spring 
* Professional Edition free for students!
* Sonar lint plugin for good programming practices

## Communications with Discord
* GitHub notifications
* General project discussions
* Meetings with and without screen sharing
* Programming with communication!

## Project Management with GitHub and Git
* Will use a project for each sprint 
  * Kanban board for each sprint
* Documentation will be used on the GitHub Project Wiki

# Architectural Design 
* So the general idea of MVC is to have no coupling with each layer. The view would communicate with the back end with HTTP Requests  and the back end Controllers would be just an API.  I worked a lot with MVC at my internship but we just can't do this if we have Vaadin. MVP comes in and saves us from this.

* MVP couples the View and the Presenter in a weird way. We discussed how we can decouple it as best as possible so we can have a proper hierarchy of design.

* We have not made any actual project planning development decisions. I cannot stress that enough because I want everyone to have their say in that.  I want everyone to be able to discuss what ideas they have, and what they want things to do and look like.

* For the actual hierarchy of design, Jake and I needed to veto these decisions and have a clear idea if we want to start this as soon as possible. But we both want your feedback so we can approve it as needed! In the first sprint, things can change like crazy, if we need to couple things more or decouple other things. 

* So for our example so I can better explain it to you I will use 5 classes. So lets look at the MODEL-VIEW-PRESENTER

## Model
_User.java_
* This would be our POJO. Would have absolutely no functionality except the variables and getters and setters. This is simply our information about the object User

_UserRepository.java_
* This will extend JpaRespository from Spring. 
`public interface UserRepository extends JpaRepository<User, Long> {

    List<Customer> findByLastNameStartsWithIgnoreCase(String lastName);
}`

## View
_ProfileView.java_
* This would be annotated with the Vaadin annotation @Route("Profile"). So when we connect to our website  (localhost:8080/profile) this View will show!

* This is our front end component. This is our html but in Java. So each webpage we will need will have its own View.java class. With Spring with will Autowire our ProfilePresenter! So this will allow it to already be loaded in with the class and be able to use the methods. 

* No need to create the ProfilePresenter object. It will be in the constructor of ProfileView(ProfilePresenter presenter) and you can use all of the presenters me

* Our view will have the different listeners (internal or external to the class). All these listeners will do is call its associated Presenter method

* This will ultimately be the database for User. With whatever database we decide to use, it will auto generate  the tables for us. Each User will have one of its variables annotated with @Id and that will be the id in the table for that user. It can be anything, Long, String, Int. In our User class we just defined a Long ID and annotated it with the @Id

## Presenter
_ProfilePresenter.java_
* This method, will simply be a communication link. We will do 3 things in these presenter classes
1. Grab the data (if there is from front end)
2. Log what is going on in our program
3. Call the Service class to deal with back end 
4. (OPTIONAL) This methods can return things to the front end or not.

_UserService.java _
* This will be our actual back end that deals with everything for user. This will have our CRUD operations (Create, Read, Update, Delete) (so the repository of user will be autowired into the class) It will have also every other method that the User Object needs.

* So we defined 5 classes to make an entire web page.
1. ProfileView - loads the webpage on localhost:8080/profile
2. ProfilePresenter - retrieve, log, call services
3. User - Our model 
4. UserRepository - Our models DB
5. UserService - Our back end element to deal with the object user

* So let us have an example!

* Jake clicks on the change name button on the webpage and inputs a new name of "Dancing Banana Man" and presses the save button (all theoretical), The ProfilePresenter listens to the save button click and gets all happy, and then calls the method profilePresenter.changeProfileUserName(String foo), this method will log that the user is changing his name and when it is sucessfully done. The presenter method will call the UserService and update the user. The presenter will then reload the view when it is finished updating. Then Jake will now be "Dancing Banana Man" on his profile
This was a totally theoretical example and has nothing to do with our actual project and is missing some important aspects but hopefully it helps to understand the design

# Roles
## 1 - Team Lead 
* Provides guidance, instruction, direction and leadership to a group of individuals (the team) for the purpose of achieving a key result or group of aligned results
* Plan and lead meetings
* Project Planning
* Development 
* Deployment with Tech Lead
* Talking with the Professor/TA

## 2 - Technical Lead 
* Responsible for the overall planning, execution and success of complex software solutions to meet customer's needs.
* Project Planning
* Development
* Deployment with Team Lead
* If developers have technical issues or questions will consult tech lead.

## 3 - Front End Developer 
* Development of the front end of the application
* Completing issues, and reviewing PR's of Front End related issues 

## 4 - Back End Developer 
* Development of the back end of the application
* Completing issues, and reviewing PR's of Back End related issues

## 5 - QA/General Developer 
* Development of smaller issues either to back end or front end of the application
* Completing issues, and reviewing PR's of issues
* Completing the QA Tests for tickets 
* Finding bugs and reporting them to team lead or technical lead


# Meetings Information 

Project Planning (In Person) - Project Planners and anyone else that wants to join and contribute 
* Duration: 1.5hr
* Before the sprint, the project planning team will create issues for the backlog and what needs to be done for the project

Sprint Planning (Discord) - EVERYONE
* Duration: 1hr
* At the beginning of the sprint, we all sit down as a group and plan our entire sprint. The entire team agrees to complete a set of product backlog items. We assign people their tasks, and set a level of difficulty for each task.
	
Sprint Retrospective (Discord) - EVERYONE
* Duration: 1hr
* At the end of the sprint, we will get together and just go through what we completed, What was positive, what was negative, what can we improve on and if anyone has questions. We will also demo basically what we have right now.