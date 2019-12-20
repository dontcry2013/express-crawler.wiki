##  Table of contents

* [Project aim](#Project-aim)	
* [Usage scenarios](#Usage-senario)
* [Scope and constraints](#Scope-and-constraints)
* [Project procedures](#Project-procedures)
* [Timeline](#Timeline)
* [Main outcomes](#Main-outcomes)
* [Project executable plan](#Project-executable-plan)
* [Project and artifact management](#Project-and-artifact-management)
  
<br/>  	

## Project aim
Evidence supports that the admission requirements for chinese highschool graduates to enter universities in Australia are lower than ones of most remarkable univerities known as '985' or '211' in China. Therefore, undergraduates of these remarkable univerities in China enjoy better academic quality. Australia Education Management Group (AEMG) is an organisation that sends undergraduates abroad to continue study for bachelor degree. To convince Australian university admissions office of the quality of undergraduates provided by AEMG, data evidence needs to be collected, processed and presented, which is the aim of the project.

## Usage scenarios
* For admission officer to confirm the academic levels of students
* For high school students to estimate admission scores of their respective province

## Scope and constraints
###  1. Project scope (crawling scope)
crawl the provicial first-class college admission levels of each year from the web pages of the Ministry of Education, crawl the college entance exma scores and corresponding rankings, filter out the blank rows in online tables, and store the data into database.

Official website: http://www.eol.cn/e_html/gk/fsx/index.shtml

Scores and corresponding rankings: http://kaoshi.edu.sina.com.cn/college/scorelist?tab=file&majorid=&wl=&local=19&provid=3&batch=11&syear=2017

Database: http://mel.cloudcampus.com.au/phpmyadmin/

### 2. Constraints
The project should have the capability of crawling and storing data successfully in the next few years.

<br/>

## Project procedures
* Crawl data from web pages
* Filt and combine data
* Store data into database
* Present information through webpages


## Timeline
The following chart shows weekly milestones and tasks to achieve them.
![timeline](https://github.com/dontcry2013/express-crawler/blob/master/public/img/day15%20timeline.png?raw=true)

## Main outcomes
* Codes to crawl data from web pages
* Database to store and process data
* Codes for test
* Webpages to present information
* Document the flow of development, including timeline, git commands, workflow guideline, different procedures for  different roles collaborators and forkers, ReadMe, project plan

<br/>

## Project executable plan
### 1. Research and Preparation - by the end of week 1
Assignees: all team members

The following features should be took into consideration:
* Set up develop environment and tools, including VSCode, Node.js, Git
* Set up Trello and GitHub
* Research about es5, js, JQuery, cheerio, MySQL
* Collect websites for data

Deliverable: 
* Software, environment and tools are installed
* Team members are equiped with basic knowledge and skills of the development of the project


### 2. Formulate daily routine and timeline - by the end of week 1
Assignees: Yawen Zheng

The following features should be took into consideration:
* Daily routine is organised as a page of Wiki with git commands and screenshots
* Timeline is executable with milestones


### 3. Create database and tables - by the end of week 2
Assignees: All teammates

This includes:
* Analysis of database structure
* Dom analysis
* List steps, functions, input and output of each function to achieve data insert

Deliverable: The database contains three tables for provices, admission levels and overall data separately


### 4. Insert combined and simplified data into table - by the end of week 3
Assignees: Chenchen Tan; Xinghao Li

This includes:
* Crawl first-class and second-class college admission levels from webpages
* Combine data 
* Remove invalid data
* Insert
* Exception handling

Deliverable: The data stored in database will be presented for further development


### 5. Write test cases, test codes for each function and conducting tests - by the end of week 4
Assignees: All teammates

This includes:
* Tests for selevtors
* Tests for utility
* Tests for database
    
Deliverable: The leaks of the code would be revealed by testing with various inputs


### 6. Improved program according to errors in tests - - by the end of week 5
Assignees: Chenchen Tan; Xinghao Li

This includes:
* Input types
* Out of bounds
    
Deliverable: The robustness of the code would be improved after completing from errors in tests 


### 7. Insert combined and simplified data into table - by the end of week 6
Assignees: Chenchen Tan; Xinghao Li

This includes:
* Crawl provincial college entrance exam scores and corresponding ranking in the province from webpages 
* Remove invalid data
* Insert
* Exception handling

Deliverable: The data stored in database will be presented for further development 

### 8. Write test cases, test codes for each function and conducting tests - by the end of week 6
Assignees: All teammates

This includes:
* Tests for selevtors
* Tests for utility
* Tests for database
    
Deliverable: The leaks of the code would be revealed by testing with various inputs

<br/>

## Project and artifact management
The following will be performed to help manage the project:
* Documented daily routine to remain teammates of daily tasks
* Timeline and executable plan are formulated and followed
* Organiesd and documented Git commands in Wiki for effecient usage
* Utilizing Trello to allocate tasks to each teammate and oversee project progress
* Daily meeting with supervisor to report problems and receive feedbacks
* Daily meeting with teammates to follow progress
* Weekly meeting with team members on Monday 10 AM
  * review -- what was done during the previous week
  * planning -- what will be done in the next week
  * discussion -- discuss any current thoughts/problems/ideas
* Demo of outcomes
* Utilizing GitHub to collect summary documents, source codes and deliverables

The following approaches will be taken to capturing the knowledge, source codes and deliverables created throughout this project:
* Trello: https://trello.com/b/ox9S4dX7/2019-t3-internship
* GitHub: https://github.com/dontcry2013/express-crawler


