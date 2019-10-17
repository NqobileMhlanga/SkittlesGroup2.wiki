### **1. Architectural Representation**

This document presents the architecture as a series of views; Logical view - Class diagram, Process view - Activity diagram, Development view - Component view and Physical view - Deployment view . These are views on an underlying Unified Modeling Language (UML) model.
Before, jumping into the Views, Audience refers to people who will be dealing with the particular view at that time and Area explains what each view achieves.

### **1.1 Logical View**
* Audience: Students in Software Design Wits 3rd year class,Product owners(maybe students,lecturers,and outsiders)
* Area: Functional requirements, system layers, describes the design of object model. This is the end user view of the system.

### **1.2 Process View**
* Audience: Developers, Integrators.
* Area: Non-functional requirements, describes the design’s concurrency and synchronization aspects. 

### **1.3 Development View**
* Audience: Developers, Testers.
* Area: Software components, describes the modules and subsystem divisions of the system.

### **1.4 Physical View**
* Audience: System engineers, Deployment managers.
* Area: Persistence- describes architecturally significant persistent elements in the data model. Describes the mapping of the software onto the hardware and shows the system’s distributed aspects.

### **2. Architectural Goals and Constraints**
There are some key requirements and system constraints that have a significant bearing on the architecture. They are:

### **2.1 Server side**
Skittles is a mobile application.To prevent much over head work and expenses like security,scaling ,pre-warming etc the project will be hosted on firebase(google NoSQL database). This will allow the application to be used by the whole class say during sprint retrospective without failing to handle the load since the google cloud will be handling our load through it load balancing function.

### **2.2 Client side**
Students will be able to access through a mobile app both IOS and Android.Target devices will be at least latest versions.

### **2.3 Persistence**
Real time database Firebase

### **2.4 Reliability/Availability**
The system will be subjected to several continuous testing (unit testing, integration testing, system testing) before being deployed to make sure that the system is reliable. These tests will be implemented at every phase of development. Firebase database is google managed so the overhead of security,scalability will be mostly handled by google servers 

### **2.5 Performance**
The application uses very light memory it mostly centered around messaging.

### **2.6 Development tools**
Android studio,
Firebase,
Java

### **3. Architecturally Significant Use Cases**

**Use Case Diagram:**

![](https://github.com/SimbarasheJehol/SkittlesGroup2/blob/master/wiki%20diagrams/use%20case-Page-1.png)

**Use case diagram explanation**
## *The product owner initialize the whole process by writing the product specification,the sprint objectives,and after each sprint the product owner has to write the sprint review for marking purposes
## *The development team (students) break sprint objectives into user stories,they use the messaging platform for chatting project related issues and chat-bot is used to initiate the daily scrum
## *Lecturers uses mostly the sprint review comments to grade students and they have a super user in the system 




