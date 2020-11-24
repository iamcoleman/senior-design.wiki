## High-Level Design Diagram

![Design D0](https://github.com/iamcoleman/senior-design/blob/master/Senior%20Design%20Assignments/Design%20Diagrams/design-D0.png)

- User interacts with the web interface
- Web interface sends user queries to the back-end
- Back-end gathers textual data from social media sites
- Back-end then performs sentiment analysis on the textual data
- Analysis results are then sent to the web interface and displayed to the user

## Mid-Level Design Diagram

![Design D1](https://github.com/iamcoleman/senior-design/blob/master/Senior%20Design%20Assignments/Design%20Diagrams/design-D1.png)

- The web interface is built in React and will have two main functions:
  - Home Page for exploring popular queries and submitting a query
  - Results Page for displaying analysis results in an easy to digest format
- Back-end has two main components:
  - Node.js server use for connecting all the different pieces of the application
  - Python Engine for performing the actual sentiment analysis

## Low-Level Design Diagram

![Design D2](https://github.com/iamcoleman/senior-design/blob/master/Senior%20Design%20Assignments/Design%20Diagrams/design-D2.png)