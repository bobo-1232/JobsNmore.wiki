Phase3
Version 0.3
Phase 3 of the IDB project.

Overview
Welcome to the Documentation of the JobsNMore Project. Built by Willy Resendiz Torres, Cade Taylor, Javier Ramirez, and Jesus Munoz-Castaneda. JobsNMore is intended to be a one-stop website that can bring together all the websites you would normally visit during a job search into one website.

Introduction
In order to provide the user with the most options possible while still making the scope of the project feasible, users are able to search for jobs by location, job title, and skills, and they will also be able to find courses that can be used to improve their marketability and would provide the users with new marketable skills to add to their resumes.

Problems addressed:
Time-consuming job search
Job seekers often have to visit multiple job search websites to find suitable job openings, which can be time-consuming and frustrating. JobsNMore can provide a one-stop solution that saves time and effort.

Lack of training and development resources
Job seekers may not be aware of training and development resources that could improve their job prospects. JobsNMore can provide a directory of courses that can help users enhance their skills and improve their marketability.

Use-cases:
Mary is an experienced professional who is looking to switch careers. She uses JobsNMore to search for job openings in a new industry and finds a few that match her skills. She also finds training courses on JobsNMore that can help her develop the skills she needs to be more competitive in her job search

John is an undergraduate student who is interested in working in the tech industry. He uses JobsNMore to search for current job postings in his area and notes the skills required. He signs up for recommended courses to acquire the necessary skills to apply for similar roles in the future.

Tools
JobsNMore uses several different APIs and tools to make the best user experience possible. The website framework was built in Python using Flask. The front end was designed using CSS, Javascript, HTML, and React.

There are several APIs that we are working to implement on this site.

GitLab API
The first of these is the GitLab API. We are utilizing the GitLab API in order to track the number of commits, issues, and unit tests that each group member performs. We implemented the GitLab API in order to provide a visual idea of how much contribution each group member offered through the process of the group project.
BLS Public Data and LinkUp Job Search
The next API we are utilizing is the BLS Public Data API and LinkUp Job Search. This is an API that is intended to provide raw economic data from the Bureau of Labor Statistics (BLS). We use it on our website in order to provide information on job availability and the jobs available for us to sort through and show the user.
Skills APIs
The next group of APIs is made up of Skills API and O*Net My Next Move Services API. We utilize these APIs in order to fill out the list of useful skills that someone might use in their job search. We use the API lists in order to give the site a list of useful skills to provide to the user or to give the user a large list to search in to find the skills that are the most applicable to them.
Locations APIs
This group of APIs is comprised of several different APIs provided by Roadgoat and O*Net Web Services Check Out My State API. All of these will be used in conjunction in order to provide us with accurate job information based on the most populated cities. We will also use the information to provide job information and listings for the cities with the fastest-growing job markets. This will be used to best give the users an effective experience in their job search efforts.
We also use several tools in order to build the infrastructure that gives us the ability to provide users with this website. Firstly we use Flask as the backbone of the website. Flask is a tool that provides an easy and useful connection between the front-end and back-end of the website. We also use a tool called React. React is a Javascript library that is used in order to create a smooth user experience, providing developers with the tools to create an interactive and smooth user interface.

Our backend database uses SQLAlchemy and PostgreSQL. These two are database management systems and they can provide a consistent user experience across different, separate visits to the website. This can be achieved by storing and saving user data such as login information that gives the users the ability to log in to a profile in order to save their progress and job applications, skills, and preferred locations.

Hosting
We intend on utilizing the Google Cloud Platform in order to host our website and make the website available to the public. We will acquire our custom URL from Namecheap. We will be using the Google Cloud Platform because Google provides many different services that are available to developers. It will also give us the ability to only select the services we absolutely need to be able to give the users the best experience possible. We also chose to use the Google Cloud Platform because it is trusted by many of the top 10 retail companies which give us the confidence to choose GCP.

The GUI will be built using Bootstrap. Bootstrap is a front-end framework that we utilize in order to develop a smooth, responsive, and mobile-first front end. Bootstrap provides developers with templates for buttons, navigation, typography, and other interface components.

Other
This page will periodically be updated as time goes on in order to provide documentation of our progress in developing JobsNMore. ![image](https://github.com/bobo-1232/JobsNmore/assets/92992248/c501af87-5cb0-4fbe-b637-3f52f9748af6)

Initial Database Models Design
After deciding on initial APIs and knowing what data to expect to get from scraping, an initial database design was created. The initial database design included 5 models: locations, jobs, courses, skills, and industries. The first 4 models were planned to be used to store the information which would be rendered on the main website and the ‘industries’ model was created to store extra data about the industries we were finding jobs in for potential future use. Relations and keys were also roughly planned but we wanted to wait to make a fully rendered model till we knew what data we had. The database design is meant to be fluid and changed as we get more data from scrapping and be updated to better suit the frontend as it changes. The initial models designs are described below.

Locations
-City -State -Unemployment rate -Average Salary -Average rent -Crime rates -External link (link to google page or wiki page)
Jobs
Name -Company Title -Location -Link to job applications -Date Posted -State -skills Courses
-Name -Time to complete -Cost (Paid or Free) -The provider (Coursera/Udemy/Youtube) -External link Skills
-Name -Certifications -Soft/Hard Skills -Industries -Potential Jobs Industries
-Name -Jobs -Salary
API implementation
On our website, we utilized several different APIs to improve the user experience. The first of these we make use of was the GitLab API. We implemented this on our about page in order to provide insight into the internal communications and work that each individual team member put into creating our website. It displays the number of commits, issues, and unit tests created by each individual team member. Through the GitLab API, all of the data is updated automatically and immediately and is displayed on the About page under each member’s individual personal information. It is also displayed with the total number of each of the commits, issues, and unit tests.

Next, we used several APIs in order to gather information on demographics and populations in order to select the top 30 cities to search for job openings. The API we used was Road Goat. This was implemented on the backend by scraping data using PostMan to compile the necessary data and the data was added into a database to be displayed on the locations tab.

The Industries were decided upon based on the popularity and job density, then job codes and other various information were acquired using the O*Net Career Cluster API using Postman and was added into a database to be utilized in finding the jobs for each industry and city. The median salaries were gathered using the O*Net Occupation Info API and the averages of the top 6 jobs in each career cluster were averaged and added to the Industries information.

Next was the jobs. The jobs were gathered using Postman and the OneCareer Stop based off of the information gathered from the career clusters and the locations. The top 6 jobs for each industry were gathered using Postman. Then all jobs acquired were added into a JSON file to be implemented and displayed on the Jobs tab.

Finally, we implemented the Courses APIs, along with the Skills APIs. Courses were chosen based off of the Skills API data that was gathered utilizing the O*Net My Next Move API that gathered information about all of the skills necessary for each job code that we acquired from the Industries. Then, using the various skills we determined would be necessary for each job code, courses were found that would be helpful to be able to improve your skills to help with finding jobs.

Models Design
Since scraping the data new models have been added to the database. Skills was split into to two tables basic_skills and tech_skills, additionally detail models were made for the each of the skills, an occupation model was added which is a model that includes generic job information, and two associative tables were made for the many to many relationships between occupations and both the skills models. Model keys and attributes are constantly changing but here is an ER diagram of the current database with the models.

![image](https://github.com/bobo-1232/JobsNmore/assets/92992248/50f7515f-85ad-4c37-acf1-c7ae1c7d5d9e)

Sorting
The current version of this website has improved previous iterations of its display of models, now including a more visually pleasing tile-based way of displaying each entry of each entity. Furthermore, it is possible to navigate through each one of the models by clicking on an entries attributes. This means that, for example, a user will be able to see enter the entry of Los Angeles in the Locations website by entering the entry of a job located in that city. Each one of the models is able to be visualized using a pagination system, in which the data is divided in pages with a fixed amount of entries in each of them. A picture of an example model is provided below. In each of the model pages the user can choose an amount of entries, ranging between 10 to 100, to see at the time (A). In this way, the number of entries will be defined, and the number of pages will be updated automatically at the bottom of the webpage, increasing or decreasing depending on the number of entries to be displayed simultaneously. As we expect to present the data in our website in a legible and understandable way, each model is capable of being displayed based on a user-defined sort based on each of the model’s attributes. As it is currently implemented, the sorting function is controlled through two dropbar menus, one to decide the attribute in which to base the sort (B), and another to decide whether the sort will be ascending or descending (C). Each one of the attributes in (B) will updated for each model’s website to reflect its respective attributes to be sorted through.

Searching
As job searching is at is core an indivudalize experience, so it is of great importance for the website to display data in a way that can be tailored to each user’s needs. The searching capabilities were implemented in a per-model basis, meaning that each individual model page has a search bar to look for one or more entries based on a text query. This is achieved through the navigation of two forms. In the first one (D), the user defines which attribute will be searched, while the second (E) controls the value to be matched to make the search. The implementation of the searching capabilities of each model used built-in Postgres methods based on Regex, which allows comparison of a query with the entries‘ values, without the former having to be an exact match. As such, the searching functions are more user-friendly because the search text does not have to perfectly match the value of an attribute to return a matching entry. Furthermore, multiple entries can be matched to a text query, meaning that user can freely navigate to further select whichever observation they are interested in. With this functionality, each user will be capable of efficiently navigate the website’s data, and determine which pieces of information are most valuable to them and their job-searching endeavor.

Website URL
To obtain a cleaner and more professional website, it was decided to obtain a proper domain to host the website’s final version. Through the use of the website NameCheap, it was possible to secure the URL [www.jobsnmore.me](http://www.jobsnmore.me/), that would be finally used. This way, it was possible to route the previously used URL from GCP to this new website, thus giving it a clearer and formal identity that can be more easily accessible to users.

API Documentation
The website has support for a different array of API calls. Most of these are related to the retribution of data from the website from the models in our database. The complete documentation of the website’s API functionality was done through the use of Postman. In the designed workspace, all of the different API endpoints were gathered, as well as some examples whenever it was fitting, in order to provide an instructive guide on the use of this platform. In total, there are 21 API endpoints with which the user is able to get data from the jobs available, location of jobs, career clusters, courses, and skills. Furthermore, additional information unrelated to the model is included too, such as an API pointing towards the contact information of the webpage, developers contributions, emails, and GitLab username, as well as checking the results of unit tests. This way, through the use of this documentation, any developer with the necessary background information will be able to gather any necessary data and get the most out of this website’s tools.

User Stories
These are user stories we wanted to implement onto the website. Below is the time estimate versus the actual time spent on each one.

Story 1
As a user when looking at the different occupations on the occupation page I want a way to then look at all jobs for that occupation type Estimated: 6hr Actual: 8 hr
Story 2
As a user when looking through the courses I want a way to see what jobs that course will help me earn Estimated: 5 hr Actual: 6 hr
Story 3
As a user when looking through the locations I want to be able filter and search through the locations as well Estimated: 6 hr Actual: 7 hr
Story 4
As a user when looking at a job opening from the jobs page I want to be able to see the info about the occupation as well as courses I can take to help me earn that job Estimated: 5 hr Actual: 5 hr
Story 5
As a user I want a way to search and filter the jobs when I'm looking for jobs on the jobs page Estimated:2 hr Actual:3 hr
Story 6
As a user I want a navigation bat that makes it easy to swtich between the different pages on the website Estimated:0.5 hr Actual:0.5 hr
Story 7
As a user I want to be able to look at jobs for certain locations when I'm on the locations page. I want to be able to then be able to search and filter through the cities.. Estimated:4 hr Actual:5 hr
Story 8
As a user I want to be able to look through the occupations page and see different types of occupations and their job stats. Estimated:3 hr Actual:3 hr
Story 9
As a user I want to be able to navigate to the course page and then search through the courses page looking for courses that are helpful for gaining a job. Estimated:3 hr Actual:4 hr
Story 10
As a user I want to be able to search through the jobs page looking for jobs. \ Estimated:5 hr \ Actual:6 hr