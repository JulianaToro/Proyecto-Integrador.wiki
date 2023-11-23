# Deliverable 4: PMV + Documentation


## 1. Project requirements

| Requirement identifier | Requirement | Developed (Yes / No) |
| :---         |     :---      |          ---: |
| Singup   | user registration form     | Yes   |
| Login    | login form for user       | Yes      |
| Analytical database   | database to store the analyzes carried out     | Yes   |
| User database    | database with registered users       | Yes      |
| Automatic data analysis   | Automatic analysis with algorithms for a business database     | Yes   |
| Report generation    | General reports obtained from the business database     | No      |
| Enterprise database   | Database with information about a company to analyze    | Yes   |
| Dashboards    | dashboard with tables and graphs that explain the analysis      | Yes      |
| Large data support   | AWS cloud development to support large volumes of data    | No   |
| Front end of the page    | Front html of the screens required for the project      | No      |



## 2. Poster
The following image is the one pager poster of the project:

![image](https://github.com/JulianaToro/Proyecto-Integrador/blob/5456f32ca8ac9d7c9061fb984c00f9ee44a4c8b9/Diagrams/Poster%20entrega%204.png)



## 3. System design

### 3.1. Data Model

![image](https://github.com/JulianaToro/Proyecto-Integrador/assets/93448472/226d7658-eaf2-4a98-a2c6-2f78877f98cc)

The data model shows the four main elements for DataYa which are companies, user, data and reports / dashboards. For each element, the information that will be entered into the different layers of the project is shown.

### 3.2. Component Diagram 

![image](https://github.com/JulianaToro/Proyecto-Integrador/assets/93448472/8d19fc90-f777-45c3-bf13-cfb0903c9906)

In this diagram you can see the process of the software components and how they interact with each other. It starts at the client's web layer with the authentication of the client, be it the company or a company employee (user). Then move on to the data management layer where you will find the database provided by the company and the database of registered customers. It moves to the last layer of analytics & Bi in which the information is processed and reports and dashboards are obtained, in addition to allowing queries to be made. Finally, it returns to the client's web layer where everything obtained in the analytics & Bi layer would be displayed.

### 3.3 Deployment Diagram
![image](https://github.com/JulianaToro/Proyecto-Integrador/blob/bfa3a78724ddb0ee3ff9842483647a1829e3c13d/Diagramas/deployment.png)

Through this diagram it is shown the nodes included within the project, the client interact with the node of visualization, this node requires the information from the node with the analytics component, and this nodes requires the information from the data base in the last node


## 4. Usability analysis


| Comment/Observation | Possible improvement action | Improvement implementation (Yes / No) |
| :---         |     :---:      |          ---: |
|  DataYa is designed only for one type of database so it is not for any company.  | Be able to analyze various types of databases     | Yes    |
|  It is a very good project but very extensive    | remove some features that are not so necessary       | Yes      |


## 5. Repository

![image](https://github.com/JulianaToro/Proyecto-Integrador/assets/93448472/41ac6aea-46e5-45a1-8cfe-5cd2f01511ca)

**Link:** https://github.com/JulianaToro/Proyecto-Integrador

## 6. Video
**Video Pitch:** https://youtu.be/BOZf5YHAATA

## 7. Project Management

**Backlog:**
https://github.com/users/JulianaToro/projects/3/views/1


**Weekly:**
https://github.com/JulianaToro/Proyecto-Integrador/wiki/Weekly


**Retrospective:**

* What should we continue to do (best practices)?

Communication as a strong asset and requirement for development work

* What should we start doing (process improvements)?

For future projects, a strong basis of technical knowledge is an advantaje otherwise it is required a self-drive to learn quickly

* What should we stop doing (process problems and bottlenecks)?). 

For future projects, avoid dead time in the development


## 8. Sprint Review
https://eafit.sharepoint.com/:v:/s/Pruebas765/EcRjCeVK2ahEr1dG9c6bs2EBdLbBKXMPOtxFsK-nSAtJiA?nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZyIsInJlZmVycmFsQXBwUGxhdGZvcm0iOiJXZWIiLCJyZWZlcnJhbE1vZGUiOiJ2aWV3In19&e=fymuuY