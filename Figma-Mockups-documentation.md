## Overview

This document provides an overview of the Figma mockups created for CSF. The mockups are designed to visually represent the user interface (UI), workflows, and key functionalities of our web-app. Main screens and components are annotated to convey their purpose, interaction, and dependencies.

## Purpose

The purpose of these mockups is to:

* Serve as a visual reference for developers during implementation.
* Provide a foundation for discussing and refining UI/UX design decisions.
* Facilitate collaboration across team members.
* Act as a communication tool for stakeholder to preview the design

## Sneak Peak of the Mockups 

### Login page 

![Screenshot 2025-01-21 225925](https://github.com/user-attachments/assets/ac4a99bd-8b74-42c9-b3e9-1294a263c2ae)

The purpose of the page is to allow the user to login and to access the dashboard. For the first login, each user already has predefined username and password. After the first login, they can change that in the menu. There is also a "forgot my password" feature where the user is sent an email to reset their password. And the page is definitely responsive: 

![image](https://github.com/user-attachments/assets/6c2e31f4-cf40-4fc4-a88e-dc578743ffeb)

### Sidebar 

![Screenshot 2025-01-21 230105](https://github.com/user-attachments/assets/c326f173-c8eb-47f4-af8e-6b28e4300d60)

The sidebar is a really accessible element since it allows the user to go smoothly from a page to another. Some key features include: 

* Responsive Design: the sidebar is collapsible on smaller screens and becomes a hamburger menu button. 
* Hover Effects: when hovering over a link, its background color is different than the other links
* Active state: When the user is on a page, that page has a bold effect with a change of background color compared to the other links. 
* profile picture at the top with the name of the user. 

### KPI dashboard page

![Screenshot 2025-01-18 182121](https://github.com/user-attachments/assets/ab90b35f-e296-4d3e-a7c6-834ec29e8982)

This is one of the most important pages of our website. The user is able to see the progress in the manufacturing process by analyzing the different metrics such as Order Picking Accuracy, Cycle Time Per Order, ...

#### Some Key features: 


* Pie charts 
* Bar graphs
* Line chart
* Area chart with a dropdown menu

According to stakeholder feedback, this page will be redesigned to meet stakeholder requirements as perfectly as possible. More specifically, this is what is going to change: 

* The layout: not all cards will have the same size, and this allows for proportionality between each container and its content
* The colors will be changed to match more the colors of the company and to make things look more professional. 

### QA tasks 

At CSF, each part goes through 3 main steps (in order): 
- production 
- paint 
- Final 

![image](https://github.com/user-attachments/assets/9eda3d1b-fcdc-413a-84f1-e1007744cca4)

Note: This page is only accessible to QA staff. 

#### Explanation of the process: 

1- When production is complete, the checkbox is checked, then paint starts

2- When paint is done, its checkbox is ticked. 

--> Now that both steps are done, the status goes from "In Progress" to "Completed", as we can see from the second row.
At any point in time (after production, or after paint), an error can be reported by pressing on "report error", and a popup message appears to describe the error (which step of the manufacturing process has an error been found), then an "error fixed" button appears. The status goes from "Completed" or "In Progress" to "Error". we can see that in row 1. 

3- If the error has been fixed, the user clicks on "error fixed" and the status goes from "Error" to "In Progress". 

4- Final QA is the last revision to make sure everything went well. It is automatically checked when the status is "completed". The checkbox is disabled if the status is not "completed", as we can see in row 3. 

## Component Reusability  

![2-e72560e0](https://github.com/user-attachments/assets/8758e8f8-c9e7-48d6-ab21-8c99b3e60c39)
![1-e72560e0](https://github.com/user-attachments/assets/089b610c-68c4-4c40-9bf7-a42a46b80265)

These 2 pictures are from 2 different pages in our website. we want all pages to be homogenous, and the best way to do that is to smartly reuse components, such as a the Table component in that case, as well as the search bar, etc. 

Some benefits of component reusability: 

* we save time and effort, which allows us to focus on creating new features or focusing on something with a higher priority. 
* Reusing components ensures uniform functionality and design across different pages, leading to a more cohesive user experience.
* It's easier to scale the system later on. 
* The code is neater since there is no duplication. 
* The system is more reliable since the component would be thoroughly tested and refined. 
