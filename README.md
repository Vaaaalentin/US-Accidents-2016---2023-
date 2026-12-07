# US-Accidents-2016--2023-
Programing for Data Science
Hugo ALATRISTA-SALAS
Final project
1. Introduction
Many phenomena can be represented by data. The modeling process starts with identifying requirements,
including information requirements. Next, objects that simplify reality are identified and described by their
attributes or characteristics. These objects and their attributes are then stored in data repositories, such as
databases, data warehouses, data lakes, and spreadsheets. Then, instances of these objects are created and
the database is populated. Data is essential for extracting information that helps us better understand the
phenomena we are studying and for building indicators that support decision-making (data-driven decisionmaking).
In this final project, the techniques learned in this course will be used to extract and visualize useful
information from a complex data source.
2. Project goal
The aim of this project is to create a visualization prototype showing key information extracted from a
multidimensional dataset. To achieve this, we will use the Knowledge Discovery in Databases (KDD) process
to analyze and extract useful information from a real multidimensional dataset 1
. Each method or technique
used for this purpose should be implemented in a function — using def name function(): — and add the
parameters you think are necessary. Of course, you can reuse or improve methods implemented in previous
lab sessions. Finally, all the functions created must be called from a main function implemented at the
end of the project, which also launches the visualization prototype. See the code box at the end of this PDF
file for inspiration for your notebook. It is important to note that the material from this course (slides, labs,
and Python code) can be used for the final project.
3. About the dataset
As mentioned in the project goal, we will analyze a multidimensional dataset. A multidimensional
dataset is composed of three dimensions: 1) temporal, 2) spatial, and 3) analytical. The temporal dimension
stores when an event occurs; the spatial dimension stores where an event occurs; and the analytical dimension records an event’s characteristics. The first step of this project is to select a multidimensional dataset
according to the team’s interests. Various websites offer multidimensional datasets for learning data science.
Some of these websites are:
Kaggle: https://www.kaggle.com
EM-DAT: https://doc.emdat.be
Google dataset search tool: https://datasetsearch.research.google.com
1https://www.kdnuggets.com/gpspubs/aimag-kdd-overview-1996-Fayyad.pdf
1
Taxi dataset: https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page
Miscellaneous datasets: https://github.com/Call-for-Code/logistics-weather-geo/wiki/
DataResources
NOAA’s archived environmental data: https://www.ncei.noaa.gov/access/search/index
Humanitarian data: https://data.humdata.org/dataset
Important: The selected dataset must be validated by the instructor before proceeding to the next
step.
4. Tasks and its evaluation
This project is evaluated based on positive and negative points. The following list describes how the
points should be awarded based on the main tasks to be completed for this challenge.
1. [2 points] Create a notebook, upload the data found by the team and store it in a structure that allows
data manipulation. Explore the data using the data summarization methods provided by Python to
fully understand it. At this stage, you should at least show the number of columns and data types in
each column, the number of rows and columns in the dataset, the number of missing data points in
each column, and the range of values for each variable. Also include a markdown that describes the
meaning of the dataset used for this project in human-readable text.
2. [7 points] Information building: Create three queries to extract information from the selected dataset.
Describe what each query represents in detail, and then visualize the results. These queries will be
distributed as follows:
[1 points] A query using grouping queries from the dataset, for example, “the maximal number
of ...” or “the sum of the ...”
[2 points] A query that uses a frequent pattern mining techniques or other techniques learned in
other courses (e.g., deep learning, text mining, etc.).
[4 points] Two queries using temporal or spatial data features (one of each, if the dataset allows).
For this task, apply the forecasting and spatial clustering techniques covered in the course. You
may also apply techniques learned in other courses, as well as visualization techniques.
Note. All indicators should be explained in a markdown box detailing how they are calculated. This
includes what the indicators represent and how they will be interpreted.
3. [2 points] A visualization dashboard: Use Python Dash (https://dash.plotly.com/) or another visualization tool to organize the results of the four queries performed in the previous step. The dashboard
should include the names of the team members and the name of the dataset used for the project.
4. [1 point] Github repository: Use GitHub to organize and store your code, data, and results in a public
repository.
5. [8 points] Project presentation and demo: This will be the final step and is scheduled for the last lab
session. During this time, groups will give 5-minute presentations. Slides will be used for this purpose.
Then, a demo using the notebook uploaded to the DVLC platform will be presented. One student,
selected by the lecturer, will present the demo. This ensures that all members will master project
implementation. The session will conclude with a Q&A.
6. [1 extra point] External dataset: You can enrich your results by using a second dataset. You can also
use a second dataset to interpret your results.
2
The team will receive 20 points (plus one extra point) if they successfully complete all previous tasks,
including the project presentation and demo. However, some mistakes can penalize the final score. The most
common errors are:
1. [-2 points] If the code is not organized into functions and placed in a GitHub repository with an
informative readme file.
2. [-2 points] If at least one of the functions does not include comments about its name, input, or output,
as shown in the example in the code box. Remember to add comments to make your code more understandable and to facilitate correcting the notebook. Explain why you removed a feature or characteristic
of the dataset. Document all decisions in your notebook using comments or Markdown boxes.
3. [-2 points] If the dashboard does not work, or if there is no evidence that it works. Remember to send
an HTML or PDF file of the dashboard or other evidence.
4. [-2 points] Each indicator should be described in human terms in a text cell (markdown). Any indicator
without a description receives a -2 point penalty.
5. [-8 points] If at least one member of the team is not present in the project. Note that the student who
will present the project is chosen right before the it begins.
5. Deliverables
1. The notebook in ipynb format. Groups must demonstrate in their notebooks how they completed the
steps outlined in Section 2. Their grade will depend on their creativity and how well they follow the
instructions provided earlier. Comments describing key lines of code are also essential in this submission.
The file should be named as familyNameLeader notebook.ipynb.
2. A presentation (slides in PDF format) that describes the most important information needed to understand the project. These will be used during the project presentation and Q&A stage. Name this
file familyNameLeader slides.pdf.
3. The dashboard in HTML or PDF format: if it is necessary, you can join another file named familyNameLeader dashboard.html or familyNameLeader dashboard.pdf. This file should demonstrate that the
dashboard is functioning properly and clearly display the proposed project indicators. This step is
optional.
6. Important information
This work must be completed by groups of at least three (03) members and no more than six (06)
members (3 ≤ n ≤ 6 where n is the number of the team members). Each team must elect a leader who will
upload the project deliverables. Please note that only one submission is necessary. This is a team project
(there are no individual grades), which means that all group members must be present in the lab throughout
the project presentation. At the end of the presentation, the instructor will ask group members about
their work. If a group member is unavailable to present or answer questions, the group will automatically
be penalized by -8 points. Remember, this is a group grade, so all members are responsible for actively
participating in the project’s development.
Project Deadline: Slides, Python notebooks, and additional materials must be submitted before the last
lab session. To this end, your instructors will create folders in DVLC so that you can upload your project.
