The web application that runs on the Raspberry Pi has been written in Python with
Django web framework. This application allows the teacher to create, access and store quizzes
and quiz data. It also allows the teacher to view the real time score of the classroom. The home
page for the app can be seen in figure 6. From this page the teacher can do everything necessary
as well as start a quiz. The layout of this application is based solely on the design the marketing
students had mocked up in the spring semester of 2016. This was in guidance with the lead
marketing professor Tom Miewskwitz. After the final review meeting with the customer Dr.
Dan Graham, the application layout will be changed to his requests, and additional features will
be added. The design and usability Dan requested follows with the popular platform for quiz
polling used in classes call iClicker. This platform has a smooth, usable interface that Dan has
come to enjoy and work well with, and has requested that we try to emulate the application
interface around that platform.

The main implementation of the app contains HTML5 templates that are accessed by the
views.py module which builds and renders the pages we want. In the hardware software
interface, we do the requests to all of the known mats and collect the data into one JSON for
sending to the API. The client-side jQuery does a request to the API access point at /api/v1/data
which makes the quiz collection view collect the data from each node. The jQuery is pulling
data from this API at 200ms intervals so the collection is quick.

The client-side part of the application is written in mostly jQuery which allows us to use
a Highcharts library for graphing all of the data. This is a very handy library because there are
built-ins for almost everything. Displaying data in real-time requires an event method which is
run at 200ms and fetches all the information. This method allows the page to be constantly
updating information without having to refresh.

The following sections discuss the pieces of the web application that have been
implemented so far, and some sample screen shots of how they look. These will change in the
future as more work is done on the system, but gives a good idea of how the entire system
works for a teacher.

## 2.2.1 REST API
The main guts of the application is a REST API which essentially routes the data that is
stored in the database for both quizzes and quiz results, and allows the app to display these
results on either the quiz view page or in the pages of archived quizzes. This is also the main
access point that takes any POST requests for data that will be saved after taking a quiz, as well
as the point for uploading documents for PDF quizzes.

This API is doing the brunt of the work during a quiz as well, because the
data_access_point method is where nodes are parsed out of the nmap list, and run through a
series of requests to get data from the mats. This is used in the Quiz View controller page that
the teacher controls to start and stop polling for questions. The functionality for that page is
discussed below in detail.

Another page that uses this API that can be mentioned is when a teacher is exporting the
results to a spreadsheet. This uses a library called xlsxwriter that creates the spreadsheet by
giving the specific row and column for each piece of data requested. All of this functionality is
handle in the REST API backend, which is controlled entirely clientside in the UI. 
### 2.2.2 Home Page
The home page for the application is the main jumping off point for a teacher to do
whatever they would like. Figure 6 shows a screen shot of the main page in its current state.
There are buttons to access the student and mat assignment page, the quiz creation page, the
results page and the quiz view pages for both PDF and regular quizzes. Currently on the list of
tasks that should be done is to have a set page for a tutorial for the entire application. This is a
link of the main page right now, but has no functionality. Having a tutorial on how to build a
quiz, see the results or attach a mat to a student would be very beneficial for a teacher who is just
beginning to use the application.
### 2.2.3 Student and Mat Assign
From the home page we can start by assigning a student to a mat, and assigning their ID
number. Figure 7 shows the page where a teacher can access the student ID and mat numbers, and
create a new student – device pair. Another piece of this page that has not yet been implemented
is the ability to remove students from the page. Currently, a teacher can assign a new student to
an existing device ID, and this ID is overwritten with the new student, but there are still results
that can be processed for the overwritten student.
### 2.2.4 Quiz Creation and Archive
Moving on to the quizzes button on the home page, we start at the quizzes home page as
seen in figure 8. This page allows a teacher to select the subject for the quiz they want to create,
or just start with a basic create quiz. The teacher can also access archived quizzes that have been
previously taken or created by clicking the recent or archived quizzes links to the left. This page
can be seen in figure 11. Figure 9 shows the page where a teacher can start to create a quiz, and
select whether or not it will be a PDF quiz. Figure 10 shows the page where all data can be
entered for that question, and there is a button to cycle through all the questions that have been
created. After the teacher is satisfied there is another page that allows the teacher to review the
entire quiz and make changes before submitting the final quiz. This page then takes the entire
contents of all of the input boxes on the page and stores them as a Quiz object in the database.
The main pieces of the quiz with questions are stored as a JSON blob as see in figure 12.
### 2.2.5 Results and Exporting
The results page allows the teacher to see the final results from each quiz for each student,
and their scores. This page allows the teacher to see all of the students results at once, or choose
any individual student and show just his/her results. Figure 13 shows the results table page, and
figure 14 shows an example of the exported spreadsheet data. The data layout in figure 14 will
need to be changed to suit Dr. Graham’s needs. He requested having the data for each individual
question as well as a screenshot for each question when the submit button is pressed. 
### 2.2.6 Quiz Controller View
The quiz controller view is probably the most important piece of the application on the
client side. This page initially starts with a page to choose a quiz, and submit to start. When the
submit button is clicked the page splits into two separate windows, the quiz controller window, as
seen in figure 15, and the quiz view window, as seen in figure 16.

The teacher can scroll through each question of the quiz from the controller window, and
control the quiz view window. When a question is ready to be taken the teacher can hit start,
which starts polling for data and running the data aggregation. Another piece of this to be
implemented is a timer which the teacher can see in the quiz controller. Also a count of how
many mats out of how many are connected would be another nice thing to have. This way a
teacher can check if all children have taken part in the quiz, and then she can hit stop.
When a teacher hits start on the quiz controller, the client-side Javascript is executing an
Ajax request every 200ms to the data_access_point API, as discussed in the REST API section.
This request is collecting data from the mats in real-time, and displaying them on the embedded
Highcharts graph. 

The data is aggregated into a large JSON object which contains all the device
IDs, the questions with choices and answers, and the overall score of the entire collection of mats.
A sample output of this JSON object is shown in figure 17. This object is passed into the
results_post_point API method and is parsed to give the output for each question for each student
taking the quiz. A sample can be seen in figure 18. This data is combined and cross referenced
with the specific Quiz object from the database, checking each question and giving the student a
score for each question. The result of this is then added to the Results database table as another
entry for each Quiz.
### 2.2.7 PDF View and Upload
A request from Dan Graham after seeing the initial application from last semester was to
have the functionality of giving quizzes that are from a PDF document. As described earlier, there
is functionality to create a quiz based on a PDF quiz in the quiz view section. This allows the
teacher to follow the PDF document and create the correct choice for each question. To give the
quiz the teacher can go to PDF quiz view and either upload a PDF document or choose from an
existing one. This page is shown in figure 19. Figure 20 shows the page where a teacher can view
the PDF quiz.

The implementation behind these pages is split between two separate templates. The first
being the PDF upload section. This page uses a Javascript library embedded in the page to handle
the upload, and there is a method in the REST API section that handles the incoming data from
the file. The system pieces apart the incoming HTTP file object and writes it to a file on the
system in the static files directory. This directory is accessible from the public users of the app.
The second page is an embedded PDF library that allows the teacher to bring up the PDF in full
screen, and control the size and view of the document.

Currently, the PDF view page has not been implemented to work with the quiz controller
page. This is because it is difficult to control an embedded PDF document when there are not
separate pieces to the document. Because this was a request from Dan, it will be placed as a high
priority task for the next group working on the project. 