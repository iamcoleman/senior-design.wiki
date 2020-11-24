## High-Level Design Diagram

![Design D0](https://github.com/iamcoleman/senior-design/blob/master/Senior%20Design%20Assignments/Design%20Diagrams/design-D0.png)

- User interacts with the web interface
- Web interface sends user queries to the back-end
- Back-end gathers textual data from social media sites
- Back-end then performs sentiment analysis on the textual data
- Analysis results are then sent to the web interface and displayed to the user

## Mid-Level Design Diagram

![Design D1](https://github.com/iamcoleman/senior-design/blob/master/Senior%20Design%20Assignments/Design%20Diagrams/design-D1.png)

- The web interface has two main functions:
  - Home Page for exploring popular queries and submitting a query
  - Results Page for displaying analysis results in an easy to digest format
- Back-end has two main components:
  - A web server for connecting all the different pieces of the application
  - An engine for performing the actual sentiment analysis

## Low-Level Design Diagram

![Design D2](https://github.com/iamcoleman/senior-design/blob/master/Senior%20Design%20Assignments/Design%20Diagrams/design-D2.png)

- The web interface is built with React
- The web server is built with Node.js for it's ability to easily coordinate data flow throughout the application
  - Having the ability to make asynchronous calls to multiple social media APIs allows for huge performance speedups 
- The sentiment analysis engine is built with Python
  - Python is much more capable of performing data analysis compared to Node.js
  - Python already has many great natural language processing libraries that we are able to leverage
- In addition to collecting textual data straight from social medias, there is a "cache" database that saves things like results for common queries, general trends, and more
  - This allows for a speedup and also gives us the ability to draw more powerful conclusions in the sentiment analysis engine
