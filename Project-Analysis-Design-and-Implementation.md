## Table of contents
* [Overview](#overview)	
* [Requirements specification](#Requirements-specification)
  * [Functional requirements](#Functional-requirements)
  * [Non-functional requirments](#Non-functional-requirments)
  * [Operating environment](#Operating-environment)
* [Program development instructions](#Program-development-instructions)
  * [Development tools and technologies](#Development-tools-and-technologies) 
  * [Key functional modules](#Key-functional-modules)
* [Database design](#Database-design)
  * [Conceptual structure design](#Conceptual-structire-design)
  * [Logical structure design](#Logical-structure-design)
  * [Physical structure design](#Physical-structure-design)
* [Function test plan and report](#Function-test-plan-and-report)
  * [Test strategy](#Test-strategy)
  * [Test cases](#Test-cases)
  * [Test report](#Test-report)
* [Installation and deployment manual](#Installation-and-deployment-manual)


## Overview
The project aims to convince Admission offices of foreign universities that the academic quality of students recommended by AEMG is better than ones recruited by themselves. The main content of the project is to design and develop a system which crawling the provincial first-class and second-class college admission levels from the official website of the Ministry of Education of China by Node.js, crawling provincial college entrance examination scores and corresponding rankings in the province. Also, establish a database for crawled and filtered information.

<br/>

## Requirements specification
### 1. Functional requirements
* Crawl online data for provincial first-class and second-class college admission levels each year, which are the average scores of students recruited by Admission offices of foreign universities
* Crawl online data for provincial college entrance examination scores and corresponding rankings in the province
* Functions for filtering invalid and vacant data
* Database to store processed data
* Select students' college entrance examination scores from database developed by other group
* Output charts comparing the academic quality of students recommended by AEMG with ones recruited by Admission offices of foreign universities by comparing students' college entrance examination scores and corresponding rankings with first-class and second-class college admission levels and rankings 

### 2. Non-functional requirments
Data security, validity, integrity, real-time

### 3. Operating environment
* Visual Studio Code
* phpMyAdmin
* Node.js v12.13.0

<br/>

## Program development instructions
### 1. Development tools and technologies
* CI/CD: CI, Continuous Integration, CD, Continuous delivery. In short, it lays out some practices to follow in order for the code you write to more quickly and safely get to your users and ultimately generate value. The CI part of CICD can be summarized with: you want all parts of what goes into making your application go to the same place and run through the same processes with results published to an easy to access place. CD: code gets automatically deployed to wherever you or your users can get to it.
* TDD: Test driven development
* Node.js v12.13.0
* JQuery
* Cheerio
* npm 6.12.0
* eslint 6.7.2
* jest 24.9.0
* Git v2.24.0.2

### 2. Key functional modules
According to the above functional analysis, the functional modules of this system can be divided into several small modules. The back-end functional structure is shown in the figure.
![function module](https://github.com/dontcry2013/express-crawler/blob/master/public/img/day14%20functional%20modules.PNG?raw=true)

<br/>

## Database design
### 1. Conceptual structure design
The following shows the ER chart of the database:
![ER](https://github.com/dontcry2013/express-crawler/blob/master/public/img/day14%20ER.PNG?raw=true)

### 2. Logical structure design
According to the E-R diagram, the following relationship modes can be converted:
* Admission level mode(admission level ID, admission level name)<br/>
Primary key: admission level ID
* Province mode(province ID, province name, province Chinese name)<br/>
primary key: province ID
* Score level mode(score level ID, year, province name, art_science_division, score_level, number_of_student, ranking)<br/>
primary key: score level ID
* ncee fraction lines mode(ID, province ID, year, score, art_science_division, level ID)<br/>
primary key: ID    foreign key: provience ID, level ID

### 3. Physical structure design
The database for this project contains four tables, which are admission level, province, score level and ncee fraction lines.
* **Admission level** <br/>
This table includes data about provicial admission levels of each years and the corresponding ID. <br/>
![](https://github.com/dontcry2013/express-crawler/blob/master/public/img/dataPhy1.PNG?raw=true)

* **Province**<br/>
Data of province name and corresponding ID are included. 
![](https://github.com/dontcry2013/express-crawler/blob/master/public/img/dataphy2.PNG?raw=true)

* **Score level**<br/>
Each record in this table reveals a score and its ranking in the provience in a specfic year. <br/>
![](https://github.com/dontcry2013/express-crawler/blob/master/public/img/dataphy3.PNG?raw=true)

* **ncee fraction lines**<br/>
This table records provicial first-calss and second-class college admission level of the recent 6 years. 
![](https://github.com/dontcry2013/express-crawler/blob/master/public/img/dataphy4.PNG?raw=true)

<br/>

## Function test plan and report
### 1. Test strategy
The testing technology used in this system is black box testing (functional testing), and the design method of test cases is the equivalent class division method.

### 2. Test cases
* **Selector test cases are shown in the following table.**
![testcase1](https://github.com/dontcry2013/express-crawler/blob/master/public/img/day15%20testcase1.PNG?raw=true)

* **Utility test cases are shown in the following table.**
![testcase2](https://github.com/dontcry2013/express-crawler/blob/master/public/img/day15%20testcase2.PNG?raw=true)

* **Database test cases are shown in the following table.**
![testcase3](https://github.com/dontcry2013/express-crawler/blob/master/public/img/day15%20testcase3.PNG?raw=true)

### 3. Test report
* **Selector test results are shown in the following table.**
![testResult1](https://github.com/dontcry2013/express-crawler/blob/master/public/img/day16%20testresult1.PNG?raw=true)

* **Selector test results are shown in the following table.**
![testResult2](https://github.com/dontcry2013/express-crawler/blob/master/public/img/day16%20testresult2.PNG?raw=true)

* **Selector test results are shown in the following table.**
![testResult3](https://github.com/dontcry2013/express-crawler/blob/master/public/img/day16%20testresult3.PNG?raw=true)

<br/>


## Installation and deployment manual
### 1. Installation
* VSCode
* Node.js
* Git (Version management tool with npm)
* Clone the repo
```
git clone https://github.com/dontcry2013/express-crawler.git
```
* Install 'code spell check' in VSCode
* Install npm packages
```
# Install npm packages
npm install

# Install jest globally for test
npm install jest -g

# Install eslint globally for code standard
npm install eslint -g
```

### 2. Prerequisites
```
# Check npm version
npm -v

# Check jest version
jest -v

# Check eslint version
eslint -v

# Check global version
npm list -g --depth=0
```
