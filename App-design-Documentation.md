Welcome to the School-project wiki!
## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
* [Cap is a mobile app that intends to bridge the gap between Professors and Students. Besides offering a fun and social communication platform, the app will also allow Parents to uphold a more active role in their children’s academic success. Cap offers the latest technologies to assist Parents, Professors, and Students on their tasks. Both Parents and Professors can track Student’s progress easily. A professor no longer has to keep track of student’s attendance himself. Thanks to an innovative FAQ system that answers student’s question as if it was a personal message sent by the Teacher, professors no longer have to answer repeatedly the same question from several students. CAP manages Professor’s office hours and lets students book meetings. It organizes all assignments, grades, and become the Professor’s personal assistant. Students will also be reminded of assignments and all due dates. Students can easily manage their group projects using the App’s To Do List, which allows them to divide tasks and assign them to specific students who are part of a group. With upcoming features such as Degree Evaluation, Schedule of all future classes, Credits Transfer evaluation, CAP will provide a revolutionary easy to use the system that ensures students success. In a near future, this mobile/web app will become the number one destination for students and professors who believe that education is supposed to be intriguing and fun, and not a living hell!]


#### Audience
* [Cap targets Teachers (School Administration), student and student’s parent/ guardian.]

#### Experience
The app will have an easy to use interface.

[Back to top ^](#)

---

### Technical

#### Screens
* Welcome page: which will give an overview of the app
* Login/Log-on
* Homepage/News feed
  * Assignment feed 
  * Announcement
  * General question (from student tagged by teacher)
* Sidebar Menu
  * List of courses (1st slide)
  * Message (2nd slide)
  * Message channels
  * Course option (3rd slide)
* Setting screen
* Scan code screen (student side)
* Generate daily code bar screen (teacher side)
* Create New Course screen (teacher side)


#### External services
* Code bar api
* Callandar api

#### Views, View Controllers, and other Classes
* Views
  * Home Page feedback table view
* View Controllers
  * Login View Controller
   * Page contain email and password text field 
   * Segment controller to choose between teacher and student
   * Enter button
   * Registration button
 * Registration view controller
   * First name and last name text field
   * Email and password text field
   * Username text field
   * Verification password text field
   * email alert label and wrong Password alert label
   * Method to check if password and verification password match
 * Welcome view controller
 * HomePage view controller
 * HomePage table View Controller
 * sidebar view Controller
 * Message View Controller
 * List of Classes View Controller
 * Course option View Controller
 * Setting View Controller
 * Generate bar code View Controller
 * Scan Barcode View Controller
 * Create new course View Controller


* Other Classes
  * StudentService
    * Create student
    * Login student
    * Retrieve info
    * Logout

 * teacher service
    * Create teacher
    * Login teacher
    * Retrieve info
    * Logout

 * Helpers
    * Check Password match
 * Constants
 * Network constant
 * Codebar service
 * Message service
 * setting

#### Data models
* Teacher: 
  * Name
  * Username
  * Email
  * Phone number
  * Uid
  * List of courses
  * Create new class
  * Generate attendance code
* Student
  * Name
  * Username
  * Email
  * Phone number
  * Uid
  * List of classes
* attendance
* Course
  * Course description
  * Course uid
  * Teacher Info
  * List Student (student UID)
* Attendance
  * Date & time
  * Present (Bool)
  * Absent(bool)
  * Late(bool)
* Classes
  * Course
  * Attendance
  * Post


[Back to top ^](#)

---

### MVP Milestones
The first workable apps will contain features such as:
* Login / Reg page
* Home page
  * Announcement as feed
  * Sidebar menu
* Course list
* Check in page/ generate code
* Add student (teacher side)
* Create course (teacher side)
* Add course (Student side)


#### Week 1
_planning your app_
* Monday:Implement login/registration logic and view controller
Implement all models logic 


#### Week 2
_finishing a usable build_
* Implement home page
Home page table view controller
Home page post
Implement home page post logic


#### Week 3
* Design and implement sidebar Menu
Implement and design course list
Implement the logic of barcode and design:
Student check in
Generate barcode (teacher side)


#### Week 4
* Design Add and create course view

#### Week 5
_starting the polish_
* [goals for the week]

#### Week 6
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]

[Back to top ^](#)
