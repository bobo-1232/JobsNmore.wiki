Phase2
Version 0.2
Phase 2 of the IDB project.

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
Jobs APIs
The next API we are utilizing is the Career One Stop API. This is an API that has a large list of job openings that you can search for with different variables including location and occupation type. We use it on our website in order to provide information on job availability and the jobs available for us to sort through and show the user.
Skills APIs
The next group of APIs is made up of Skills API, and O*Net My Next Move Services API. We utilize these APIs in order to fill out the list of useful skills that someone might use in their job search. We use the API lists in order to give the site a list of useful skills to provide to the user or to give the user a large list to search in to find the skills that are the most applicable to them.
Locations APIs
This group of APIs is comprised of several different APIs provided by Roadgoat and the O*Net Web Services Check Out My State API. All of these will be used in conjunction in order to provide us with accurate job information based on the most populated cities. We will also use the information to provide job information and listings for the cities with the fastest-growing job markets. This will be used to best give the users an effective experience in their job search efforts.
We also use several tools in order to build the infrastructure that gives us the ability to provide users with this website. Firstly we use Flask as the backbone of the website. Flask is a tool that provides an easy and useful connection between the front-end and back-end of the website. We also use a tool called React. React is a Javascript library that is used in order to create a smooth user experience, providing developers with the tools to create an interactive and smooth user interface.

Our backend database will be using SQLAlchemy and PostgreSQL. These two are database management systems and they can provide a consistent user experience across different, separate visits to the website. This can be achieved by storing and saving user data such as login information that gives the users the ability to log in to a profile in order to save their progress and job applications, skills, and preferred locations.

Hosting
We intend on utilizing the Google Cloud Platform in order to host our website and make the website available to the public. We will acquire our custom URL from Namecheap. We will be using the Google Cloud Platform because Google provides many different services that are available to developers. It will also give us the ability to only select the services we absolutely need to be able to give the users the best experience possible. We also chose to use the Google Cloud Platform because it is trusted by many of the top 10 retail companies which give us the confidence to choose GCP.

The GUI will be built using Bootstrap. Bootstrap is a front-end framework that we utilize in order to develop a smooth, responsive, and mobile-first front end. Bootstrap provides developers with templates for buttons, navigation, typography, and other interface components.

Initial Database Models Design
After deciding on initial APIs and knowing what data to expect to get from scraping, an initial database design was created. The initial database design included 5 models: locations, jobs, courses, skills, and industries. The first 4 models were planned to be used to store the information which would be rendered on the main website and the ‘industries’ model was created to store extra data about the industries we were finding jobs in for potential future use. Relations and keys were also roughly planned but we wanted to wait to make a fully rendered model till we knew what data we had. The database design is meant to be fluid and changed as we get more data from scrapping and be updated to better suit the frontend as it changes. The initial models designs are described below.

Locations
-City -State -Unemployment rate -Average Salary -Average rent -Crime rates -External link (link to google page or wiki page)
Jobs
-Name -Company Title -Location -Link to job applications -Date Posted -State -skills
Courses
-Name -Time to complete -Cost (Paid or Free) -The provider (Coursera/Udemy/Youtube) -External link
Skills
-Name -Certifications -Soft/Hard Skills -Industries -Potential Jobs
Industries
-Name -Jobs -Salary

API implementation
On our website, we utilized several different APIs to improve the user experience. The first of these we make use of was the GitLab API. We implemented this on our about page in order to provide insight into the internal communications and work that each individual team member put into creating our website. It displays the number of commits, issues, and unit tests created by each individual team member. Through the GitLab API, all of the data is updated automatically and immediately and is displayed on the About page under each member’s individual personal information. It is also displayed with the total number of each of the commits, issues, and unit tests.

Next, we used several APIs in order to gather information on demographics and populations in order to select the top 30 cities to search for job openings. The API we used was Road Goat. This was implemented on the backend by scraping data using PostMan to compile the necessary data and the data was added into a database to be displayed on the locations tab.

The Industries were decided upon based on the popularity and job density, then job codes and other various information were acquired using the O*Net Career Cluster API using Postman and was added into a database to be utilized in finding the jobs for each industry and city. The median salaries were gathered using the O*Net Occupation Info API and the averages of the top 6 jobs in each career cluster were averaged and added to the Industries information.

Next was the jobs. The jobs were gathered using Postman and the OneCareer Stop based off of the information gathered from the career clusters and the locations. The top 6 jobs for each industry were gathered using Postman. Then all jobs acquired were added into a JSON file to be implemented and displayed on the Jobs tab.

Finally, we implemented the Courses APIs, along with the Skills APIs. Courses were chosen based off of the Skills API data that was gathered utilizing the O*Net My Next Move API that gathered information about all of the skills necessary for each job code that we acquired from the Industries. Then, using the various skills we determined would be necessary for each job code, courses were found that would be helpful to be able to improve your skills to help with finding jobs.

Models Design
Some changes to the models were made after the scrapping data had been added to the database.

Skills was split into to two tables basic_skills and tech_skills.
Detail models were made for the each of the skills models.
An occupation model was added which is a model that includes generic job information.
Two associative tables were made for the many to many relationships between occupations and both the skills models.
Model keys and attributes are constantly changing but here is an ER diagram of the current database with the models.
![image](https://github.com/bobo-1232/JobsNmore/assets/92992248/20408c2f-557e-4dd8-835d-f75e74742444)

Other
This page will periodically be updated as time goes on in order to provide documentation of our progress in developing JobsNMore. ![image](https://github.com/bobo-1232/JobsNmore/assets/92992248/1fc600c0-5f2a-4b6f-a43d-dc94ba65d9cb)