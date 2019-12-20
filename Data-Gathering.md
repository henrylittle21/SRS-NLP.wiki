# Project Data 🖥📝

***  
This page describes the data we used for our project as well as documents the steps that were taken to identify and obtain the data. See the [Data Collection](#data-collection) section for details on how data was collected. See the [Data Sources](#data-sources) section to obtain more information on each of the data sources we selected for our project. 

📢Stay tuned for updates, this page will be updated as progress is made on our project!


## Overview  
* [Data Collection](#data-collection)  
  - [Organization Contact](#organization-contact)  
* [Data Sources](#data-sources)  

***  

<br>  

## Data Collection  
**What Kind of Data are we Collecting?**  
Our data will be gathered programmatically and manually. Using the open internet as our source, we gathered as much science fair information as we could. We categorized our data utilizing a number of features, which are shown in the table below, along with two fictitious examples (example 1 from [here](https://www.education.com/science-fair/article/temperature-concentration-ph/); example 2 from [here](https://www.education.com/science-fair/article/force-and-the-fulcrum/)):  

School | Year | Grade Level | Competition | Placing | Category | Project Title | Project Description
:-:|:-:|:-:|:-:|:-:|:-:|:-:|--
Park City High School | 2014 | 9th | Annual STEM Science Fair | 3rd | Science - Chemistry | Does Temperature or Concentration Affect pH? | In this experiment, we will discover whether factors such as temperature and concentration affect the pH of a solution  
Malta High | 2017 | 8th | Annual Science Fair | 8th | Science - Physics | Force and the Fulcrum | To find out how much force is needed to move a lever at different distances from the fulcrum  
 
<br><br> 

**How we are Collecting Data?**  
We will use a mixed-methods approach to data collection that includes manual data collection and programmatic data collection.  
- <u>Manual Collection</u>: consists of going through each website and copying and pasting relevant information from the website into our Google Sheet. 
- <u>Programmatic Collection</u>: consists of writing a script that takes a link to a website as input and outputs sections of relevant text. The script we will use for our project leverages Python 3.8 including the [Beautiful soup](https://pypi.org/project/beautifulsoup4/) and [Pandas](https://pandas.pydata.org/) libraries.
 
<br> 

**How we are Storing the Data we Collect?**  
Data will be collected and stored in a Google Sheet. This [data spreadsheet](https://docs.google.com/spreadsheets/d/1Qh5KrIU88KgZJlD5OZ1mGgazQdSgSmTuvRTVu2M-NUw/edit?usp=sharing) has been started and will be updated throughout the project.

<br>

### Organization Contact  
Before manually or automatically extracting data from each [data source](https://github.com/henrylittle21/SRS-NLP/wiki/Data-Gathering/#data-sources), we reached out to each data source owner to see if they were willing to provide their data. The table below documents our efforts to reach out to each organization. A draft of the email sent to each organization can be found [here](https://docs.google.com/document/d/1pqhZbRJ85yh83WHYj-T-yIcmAuTYVNZBV0S2D1hp2Fk/edit?ts=5dc88503). 

Organization | Date Email Sent | Organization Response Date | Outcome   
:--: | :--: | :--: | :--:  
Education.com | 12/15/2019 | -- | --  
Science Buddies | 12/15/2019 | 12/19/2019 | Probably a no?
Though Co | 12/15/2019 | -- | --  
Science Fair Extravaganza | 12/15/2019 | -- | --  
Julian Rubin | 12/15/2019 | -- | --  
ISEF | 12/15/2019 | -- | --  


***  
***  

<br>  


## Data Sources  

### Source 1: Science Fair Project Ideas from Education.com  
**Link:** https://www.education.com/science-fair/     

**Description:** Website provides 1,594 short text descriptions of science fair projects that are organized by subject (e.g. foreign language, social studies, and science) and grade level (e.g. kindergarten, 5th grade). For each project, the following information is provided:  
- [x] Project description including grade level, type, and subject     
- [x] Resources needed to complete the project  
- [x] Detailed instructions to complete project  
- [x] Keywords related to the project topic  
- [x] External references related to project           

**Example:** An example of a science fair project description ([Retrograde Mode](https://www.education.com/science-fair/article/retrograde-mode/) project) is shown below.   

<img width="1265" alt="Screen Shot 2019-10-29 at 14 20 40" src="https://user-images.githubusercontent.com/8030363/67805809-54019780-fa57-11e9-956a-eaed744f09d6.png"> 

<br><br> 

***  

<br>  
 
### Source 2: Science Fair Project Ideas from ThoughtCo.com
**Link:** https://www.thoughtco.com/3rd-grade-science-fair-projects-609025

**Description:** This website has no specific data on science fairs. It does have lots of science fair ideas, some which have been tried and some which are fresh, sorted by grade level all the way from first to twelfth grade. Data on this site is much less detailed only with the idea and grade.
- [x] Project description including grade level and scientific idea

**Example:**     

***  

<br>  

### Source 3: 200 Science-Project Ideas That Will Wow Judges
**Link:** https://www.winter.k12.wi.us/community/sciencefair/sciencefairideas.pdf

**Description:** Basic science fair ideas. No competition data. List of 200 ideas in the younger age range probably elementary or middle school. 
- [x] Project idea    

**Example:**  

***  

<br>  

### Source 4: All Science Fair Projects
**Link:** http://www.all-science-fair-projects.com/category0.html

**Description:** Hundreds of tried-and-true science fair projects sorted by category and topic. Also has the relative difficulty of each project organized by the school level. Personal links for each project with a detailed description of the experiment process including notes such as hypothesis and results.     

**Example:**  

***  

<br>  

### Source 5: Sciencebob
**Link:** https://sciencebob.com/category/science-fair-ideas/   

**Description:** About 40 science ideas. Not much description for these examples, just the idea.    

**Example:**  

***  

<br>  

### Source 6: Science Fair Extravaganza 
**Link:** http://sciencefair.math.iit.edu/projects/   

**Description:** About 40 or so science fair projects. Broken up into difficulty level easy, medium, and challenging. Each idea has tons of information on the experiment: objective, concept, hypothesis, procedure, analysis, and conclusion.
- [x] Difficulty Level
- [x] Concept/category
- [x] Project idea title

**Example:**  

***  

<br>  

### Source 7: Science Fair Project
**Link:** http://www.projects.juliantrubin.com/science_fair_project/highschool/12th_grade/12th_grade_chemistry.html   

**Description:** Website with heaps of organized projects. They are divided by grade, home, advanced, and award-winning. Each project has a details link that provides information like title, category, grade level, award, year, affiliation, description, and yet another link to the actual tested project. 
- [x] Project title
- [x] Category
- [x] Grade level
- [x] Award won
- [x] Year conducted
- [x] Description
- [x] All other project details

**Example:**  

***  

<br>

### Source 8: Science Buddies
**Link:** 
https://www.sciencebuddies.org/

**Description:**  Over 1,200 science fair projects organized and sorted with a number of the criteria we are looking for. Wide range of studies and topics advertised as having a project for everyone.
Browse by subject or grade level to find your winning science project. With over 1,200 science projects in 32 different areas of science from astronomy to zoology, we’ve got something for everyone!
- [x] Grade level
- [x] Title
- [x] Category/Subject
- [x] Difficulty level
- [x] Description
- [x] Procedure

**Example:**  

***  

<br>

### Source 9: ISEF Science Fair Projects Database
**Link:** 
https://abstracts.societyforscience.org/

**Description:**  This is probably our most interesting example. Here ISEF has stored all projects that have been attempted. If we set the search parameters for generic then we will be able to receive a lot of data from it. The database is very organized and uses a simple recall system, but it is able to provide detail on a large number of projects. 
- [x] Category
- [x] Year
- [x] Title
- [x] Award/Placement


**Example:**  

***  
