## Data Visualization:

Upon registration users are prompted to fill out a form asking several questions about their current status. One such question asks if they are currently employed, giving them a radio button to choose yes or no; their response is then stored under their profile in our database. Additionally, we also prompt the user to enter their education history, including the college or university that they attended and we then store that as well. We intend to use these pieces of data to dynamically generate a chart displaying the percentage of graduates from their university that are currently employed and unemployed. We intend to simply take the User’s university from their profile and query the database for all employment history relating to that university. The data visualization tool D3.js appears to be a good match for our goals. The documentation and information for D3.js can be found on their [website](http://d3js.org). We will employ their Pie Centroid and Extending Arcs features to integrate into our visualization for improved interactivity.

- **Visualization Goal**: Employment percentage of User’s Alma Mater in a pie chart
- **Data Required**: User’s university, university alumni’s cumulative employment status
- **Visualization Method**: Chart displaying employed and unemployed percentage of alumni
- **Framework**: [D3.js](http://d3js.org)
- **Features**: Pie Centroid, Extending Arcs (Mouseover)

![Functional Data Visualization](https://drive.google.com/file/d/0B0Esb0H9ooziNGliRTM1VTlEbUk/view?usp=sharing)