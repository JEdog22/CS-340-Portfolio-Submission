# CS-340-Portfolio-Submission
CS 340 Final Dashboard Code and README

Project Overview

Project Overview

For this project, I developed an interactive dashboard for Grazioso Salvare, an animal rescue organization. The purpose of the dashboard was to help the organization access and analyze animal shelter records to identify animals that could be suitable for different rescue operations.

The project used Python, MongoDB, and JupyterDash to connect a database to an interactive user interface. The dashboard allowed users to filter animal records based on different rescue categories, view information in a data table, and display animal locations on an interactive map. I also implemented a pie chart to help visualize the animal data.

This project gave me hands-on experience working with databases, Python programming, CRUD operations, and connecting a database to a graphical user interface.

1. How do you write programs that are maintainable, readable, and adaptable?

When writing programs, I try to keep the code organized and separate different responsibilities into individual functions or classes. One example from this project was the CRUD Python module I developed during Project One. Instead of writing database connection and query operations directly into the dashboard, I created a separate Python class called AnimalShelter. This class handled creating, reading, updating, and deleting records in the MongoDB database.

One advantage of using this approach was that I could reuse the same CRUD module throughout the project without having to rewrite database operations each time. It also made troubleshooting easier because I could work on the database functionality separately from the dashboard. If something needed to change in the database connection or a query, I could make that adjustment in the CRUD module without having to rewrite the entire dashboard.

In the future, I could use this same approach in other software applications that need to communicate with a database. For example, an inventory management system, an online shopping application, or an employee management system could all benefit from a reusable CRUD module. Keeping database operations separate from the user interface makes programs easier to maintain, update, and expand.

2. How do you approach a problem as a computer scientist?

My approach to solving problems as a computer scientist is to first understand the requirements and identify what the program needs to accomplish. For the Grazioso Salvare project, I needed to understand what information the organization wanted to access and how the dashboard could make that information easier to use. I broke the requirements into smaller parts, including database connectivity, filtering animal records, displaying information in a table, and creating visual representations of the data.

This project was different from some of my previous programming assignments because it required multiple technologies to work together. I had to connect Python to MongoDB, create database queries, and then use those results to update the dashboard. Instead of focusing on just one program or function, I had to consider how the database, Python code, and dashboard interacted with each other.

Some of the strategies I used included testing database queries individually, checking that the CRUD operations worked correctly, and testing dashboard components as I developed them. I also had to troubleshoot issues involving callbacks, authentication, and updating the map based on the selected animal record. These experiences taught me the importance of breaking larger problems into smaller tasks and testing each part before combining everything.

In future projects, I would follow a similar process by first gathering the client's requirements, identifying the information that needs to be stored, and designing a database structure that supports those requirements. I would also consider how the information will be accessed and displayed before beginning development. This approach would help me create database applications that are organized, efficient, and better suited to the needs of different clients.

3. What do computer scientists do, and why does it matter?

Computer scientists use programming, problem-solving, and technology to develop solutions that help people and organizations accomplish tasks more efficiently. They work with data, databases, software applications, and different technologies to solve problems and improve existing processes.

My work on the Grazioso Salvare project demonstrates how software development can help an organization manage and understand its information. Before having an interactive dashboard, employees would have to search through animal records to find information that matched specific rescue requirements. The dashboard makes this process easier by allowing users to filter records, view animal information, and identify locations through an interactive map.

This type of application could help Grazioso Salvare spend less time searching through records and more time focusing on animal rescue operations. It also provides a more organized way to review information and make decisions based on the available data.

As I continue working toward my bachelor's degree in computer science, I believe the skills I gained from this project will be useful in my future career. Learning how to connect applications to databases, organize code, and develop software based on client requirements has helped me better understand how computer science can be used to solve real-world problems.

Technologies Used

Python

MongoDB 7.0.21

MongoDB Shell (mongosh)

Jupyter Notebook

JupyterDash

Plotly

Dash

Leaflet Mapping

Project Features

MongoDB database integration.

Reusable Python CRUD module.

Animal shelter record retrieval and filtering.

Interactive data table.

Rescue-type filtering options:

Water Rescue

Mountain or Wilderness Rescue

Disaster or Individual Tracking

Reset

Breed distribution pie chart.

Interactive geographical map.

Database authentication and connectivity.

Database Information

The project used the aac database and the animals collection. The database contained approximately 10,003 animal records.

The AnimalShelter Python class provided the following database operations:

Create: Insert new animal records.

Read: Retrieve animal records based on specified criteria.

Update: Modify existing animal records.

Delete: Remove records from the database.

Repository Purpose

This repository contains my CS-340 Client/Server Development project for Southern New Hampshire University. It demonstrates my experience with Python programming, MongoDB database management, CRUD operations, and developing interactive dashboards that use database information to support real-world business needs.
