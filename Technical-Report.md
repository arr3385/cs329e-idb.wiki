# Title
We are team CANJA. The members of this group are Carlos Loya, Andrew Chen, Nancy Tran, Jatin Konchady, and Andrew Rogalla.


# Design

### Data Source 

For the entirety of this project, we'll  be using the json file of books, corresponding authors and publishers. This file has a total of 152 books, with some books having more than one author or using different publishers across a series.

### Database Model

[Click here to check out our database design and models](https://github.com/arr3385/cs329e-idb/wiki/Data-Design-and-Logic)

# Tools

The server side code was written in Python using a microframework, Flask. Because the nature of the website is static, the core of the project deals with rendering the html pages. There will not be a back end database. Without a database to store and relate the data, everything was hardcoded. 

Initially, we decided to hardcode the data into the html files. We realized that there were several universal layout elements that were being shared in the pages. After deciding to cut down on the amount of html files, we moved towards integrating with the jinja template engine as a solution.

The front end presentation layer of the website was designed and implemented using Material Design Lite. We tried our best to follow the Material Design philosophy and guidelines. The site is not responsive to various layouts and aspect ratios so it will not be compatible with mobile and tablet browser clients. Currently, the website is only optimized for desktop browsers. It is most optimal at 1920x1080 resolution with an aspect ratio of 16:9. 
## Front End

### HTML
The project was a static website so it involves rendering html files. All browsers currently use the latest iteration of HTML5. In phase 2 we updated the project to use dynamic html as opposed to the static html we used in phase 1.

### CSS

#### [Material Design Lite](https://getmdl.io/)
As an alternative to Bootstrap, we decided to follow Material Design philosophy and incorporate google's Material Design Lite stylesheets and links in our pages. There was a particular problem that we encountered dealing with producing a responsive web design. We used only the desktop grid layout and did not include phone or tablet layouts, so the website has only been optimized for desktop view. Because it wasn't a responsive web design, it is only optimal at the parameters of the machine in which the html files were developed. The optimal view for the website is 1920x1080 resolution at 16:9 aspect ratio. The zoom of the browser should also be left at 100%

### JavaScript

#### [jQuery](https://jquery.com/)
We used the jQuery library to enhance our search feature on the front page of the website. We implemented their autocomplete search feature on the nav bar on the splash page. We used the .ajax function to call our backend and to populate a JSON file with all the possible book titles, author names, and publisher names. From this JSON data file we render a list of links and run each value through a highlighting function. 

This highlighting function searches through a value (a name or title) and tries to find what the user has inputed in this text. If it is successful then assigns a "highlight" attribute to that node in the value. This is helpful for the user because they can see our search results as they type and where in the title or name they query is matching. It also helps that the autocomplete function renders links so that when they click on the link it completes their search for them.

#### [DataTables](https://datatables.net/)
Data tables were implemented to display each of the model entities. The data tables function calls the backend and it returns a JSON response that it uses to populate the tables. The columnDefs option was used in the data table function to detail the column names and specify any options for each individual column. For example, we did not want the description to display on the entity page because it caused a nightmare for making it look nice. Also long URLs were not very attractive either, so they were converted into links.

## Back End

### [Virtual Environment](https://docs.python.org/3.5/tutorial/venv.html)

The application has many backend components that work together to abstract away the boiler plate code. It is important to keep these dependencies from getting confused with previous versions of python and other versions of software so isolating the application from the system environment is important. To do this we used the python package called Virtualenv and created an environment with its own copy of the Python interpreter and site-package directory. Dependencies were then installed with the pip command and stored in the isolated site-package directory and saved into a requirements.txt.

### [Flask](http://flask.pocoo.org/docs/0.12/)

Flask is a python web framework that has very little boilerplate code. It’s “Hello, World” program is only 7 lines long. It has a great extending philosophy behind it as it learned from the mistakes of other python web frameworks. The Canja team used flask to route URLs to the proper business logic of the application, in this case returning rendered HTML templates. 

### [Jinja2](http://jinja.pocoo.org/docs/2.9/)

Jinja2 is a Python template engine that is used to create HTML and returned to a user through an HTTP response. Jinja’s usefulness comes from its template tag system, which cuts down on boiler plate HTML code and allows for inheritance from similar HTML files. The Canja team used Jinja to form an HTML hierarchy of views that inherit from parent HTML files to cut down on repetitive code. In our specific use case, instead of having 3 HTML files for the authors we only needed 1 base author HTML file. 

### [Coverage](https://coverage.readthedocs.io/en/coverage-4.4.1/)

Coverage is a python package that simplifies unit test coverage. Although unit tests were not required for the assignment, it is good practice to write tests for any deployed code. To test our application the Canja team used the unittest package. We wrote tests for all the url routing functions and achieved a coverage score of 96%.

### [SQLAlchemy](https://www.sqlalchemy.org/)

The Python SQL Toolkit and Object Relational Mapper

SQLAlchemy is the Python SQL toolkit and Object Relational Mapper that gives application developers the full power and flexibility of SQL.

It provides a full suite of well known enterprise-level persistence patterns, designed for efficient and high-performing database access, adapted into a simple and Pythonic domain language.
(SQLAlchemy documentation)

### [PostgresSQL](https://www.postgresql.org/)

PostgresSQL is an open source object-related database management system. Once installed you will be able to locally host your database. For instructions on how to install PostgresSQL and create/host a database on your local machine see the guide below:

http://www.cs.utexas.edu/~fares/cs329ef17/CS%20373_files/tutorials/tutorial_install_postgres.pdf

# Hosting

This application is currently being hosted on GCP @ https://canja.fun

### Other links: 
#### www.canja.fun
#### https://cs329-184115.appspot.com/

## How this application was deployed:
Once the application was successfully built locally, the first step was to create a project on GCP. To make sure our application was ready for deployment we created app.yaml and requirements.txt file which will be used by GCP App Engine to deploy later on. We then installed Google's free flexible environment SDK (additional information and the installer can be found at https://cloud.google.com/sdk/docs/). Next we launched the SDK and created a new directory to store a copy of the application. We than navigated into this new directory and cloned our github repo. Using the command 
`>pip install -r requirements.txt`,
all dependencies were then added to the directory. The final step was to then to deploy using the command 
`>gcloud app deploy`.

These instructions can be found in greater detail via Google's guided tutorial:
https://cloud.google.com/appengine/docs/flexible/python/testing-and-deploying-your-app

Domain name was purchased through https://namecheap.com .

[click here](https://github.com/pikachuchu/cs373-idb/wiki/Custom-Domain-with-Namecheap) for instructions on how to point an AppEngine application to a custom domain from Namecheap.

## Attaching a database
Now that the application is deployed we needed to create a database. We chose to use a PostgreSQL 9.6 managed database hosted by Google Cloud Platform. 

### Steps to create a GCP SQL Database Instance:

Open https://console.cloud.google.com/ and make sure you are in the correct project

Go to products and services (hamburger button in the top left) and select SQL under the storage tab

Select create instance>PostgresSQL beta>next

Now designate an instance id and password for your database and change the zone if desired

Select create and wait a few minutes for the instance to fire up

### Connecting the application to your GCP PostgresSQL database

Now we need to create a user and a password.

You can do this using Google's SDK, but in my opinion using there GUI is easier. Open up the instance details under the SQL tab. Under the instance menu create a user: Users> Create user account> {enter username and password}> create

Now navigate to databases and create a database: Databases> Create database> {enter database name}> create

Navigate to authorizations and create a new firewall rule: Authorizations> +Add Network> {enter name and use 0.0.0.0/0 for the network}> Done

Now to change the app.yaml file:
Open up the app.yaml file and copy this code:

`env_variables:`

    `# Replace user, password, database, and instance connection name with the values obtained

    # when configuring your Cloud SQL instance.

    SQLALCHEMY_DATABASE_URI: >-
                            (user)  (password) (database name)           (database instance connection name)
      postgresql+psycopg2://[postgres]:[password]@/[idbcs329e]?host=/cloudsql/[cs329-184115:us-central1:idbcs329e] 
`beta_settings:`

    `cloud_sql_instances: cs329-184115:us-central1:idbcs329e`

Once your app.yaml file has been updated, you will need to redeploy your application (see the deploying the application tutorial in this wiki.

For a more detailed tutorial see below:

https://cloud.google.com/appengine/docs/flexible/python/using-cloud-sql-postgres


# Appendix

## Pictures and Diagrams of brainstorming and progression

### Phase 1
![Diagramming](https://github.com/arr3385/cs329e-idb/blob/master/documentation/IMG_1530.JPG)
![Data relations](https://github.com/arr3385/cs329e-idb/blob/master/documentation/IMG_1529.JPG)

### Phase 2


## Initial Home and Models view
![Models](https://github.com/arr3385/cs329e-idb/blob/master/documentation/Models.PNG)
![Home](https://github.com/arr3385/cs329e-idb/blob/master/documentation/home.PNG)

## Initial Stats page
![Initial Stats Page](https://github.com/arr3385/cs329e-idb/blob/master/documentation/Stats%20page.PNG)

## Final Stats page style
![Final Stats style](https://github.com/arr3385/cs329e-idb/blob/master/documentation/stats.PNG)