Welcome to the RWS-group3 wiki!

## Research questions
### Main research question
What are the optimum locations for road inspectors to reach incidents as fast as possible? 

### Sub questions
- What are the best optimisation methods to locate the road inspectors to reach the incidents?
- What kind of different scenarios could be classified?
- How many inspectors should be introduced to the network in total to ensure every incident has at least one inspector?


## Data
- Road incident data:
  - Types of incidents 
  - Starting time of incidents
  - Ending time of incidents
  - Location longitude
  - Location latitude
  - Highway where incidents have occurred
- Road network data:
  - Shape files of road network
  - Maximum speed of road sections
  - Traffic intensity data
- Weather data
- Road inspector location data


## Tech stack
- Git
- Visual Studio
- Python
- Anaconda
- Data story / dashboard platform

## Sprint planning
 There is a sprint meeting every week, normally on Wednesday around 15.45.

Project owners:
- Week 2: Janine
- Week 3: Joey
- Week 4: Syakal
- Week 5: ...

## Backlog - updated version (28-9-2023)
The prerequisite column shows which tasks should be completed before starting on that particular task. 

Priority will be defined as Must have, Should have and Could have.
If a task is completed it will be marked as done. When there are still things missing or a task cannot be completed yet, an explanation should be added to the remarks - column


| No. | Activity | Time | Prerequisite | Priority | Responsible | Done | Remarks
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 1 | Get familiar with using git/ set up environment | 8 hours | - | Must have | Everyone | Done | |
| 2 | Explore different optimization methods | 20 hours | - | Must have | Syakal, Chen | Done | Decided on using frequency based optimization and machine learning |
| 3 | Filter incident data | 10 hours | - | Must have | Honghao Zhao, Joey Yan | Done | |
| 4 | Find open source (speed) data to use in calculating average travel time | 6 hours | | Must have | Janine | Done | Difficult to find the right data, did find data about maximum speed and traffic intensities |
| 5 | Set up (empty) dashboard / data story | 4 hours | | Must have | | | |
| 6 | Make outline for dashboard / data story | 10 hours  | | Must have | | |
| 7 | Make descriptive statistics & visualizations of the incident data | 10 hours | 3 | Must have | Honghao Zhao, Joey Yan | Done | |
| 8 | Filter data about maximum speed | 10 hours | 4 | Must have | Janine | Done | |
| 9 | Explore frequency based optimization | 20 hours | 2 | Must have | Syakal | Mostly done | Notebook needs to be cleaned and add simulation idea for the visualisation later |
| 10 | Explore machine learning optimization | 20 hours | 2 | Must have | Chen, Joey | Mostly done | Modify the idea of machine learning and build the initial optimizer which use the coordinates as the input and calculate the travel time simply based on the straight distance. |
| 11 | Calculate minimum travel time based on max speed data | 8 hours | 8 | Must have | Janine | Done | Made some assumptions to fill in missing data |
| 12 | Create an updated NetworkX graph and file | 3 hours | 11 | Must have | Janine | Done | |
| 13 | Implement frequency based optimization | 20 hours | 9, 12 | Must have | Syakal | | |
| 14 | Combine the network X with the machine learning optimizer to update the calculation method for travel time | 4 hours | 10, 12 | Must have | Chen | | |
| 15 | Implement machine learning optimization | 20 hours | 10, 14 | Must have | Chen | | |
| 16 | Clean up and combine notebooks for the mid term | 8 hours | | Must have | Everyone | | File size cannot be too large |
| 17 | Process feedback original backlog | 3 hours | | Must have | Janine | | |
| 18 | Identify ethical implementation on the assignment | 2 hours | | Must have | Syakal | | |
| 19 | Make dashboard / data story and visualizations | 30 hours | 13, 15 | Must have | | | |
| 20 | Estimate travel time during peak hours | 8 hours | 11 | Should have | Janine | Done | |
| 21 | Find optimum number of road inspectors | 8 hours | 13, 15 | Should have | | | |
| 22 | Analyze different incident types and characteristics | 10 hours | 13, 15 | Could have | | | |
| 23 | Estimate travel time during different weather patterns | 5 hours | 11, 20 | Could have | | | |
| 24 | Estimate travel time during weekend and weekdays | 5 hours | 11, 20, | 5 hours | Could have | | | |


## Backlog - first version (7-9-2023)
| Activity  | Time | Priority | Responsible |
| ------------- | ------------- | ------------- | ------------- |
| Get familiar with using git/ set up environment | 8 hours | high | PO and team |
| Explore different optimization methods  | 20 hours  | high  | P3 |
| Implement the best optimization method  | 20 hours | high | P3  |
| Filter the data  | 10 hours | high | P1  |
| Make descriptive statistics of the data  | 3 hours | medium  | P1  |
| Find the necessary open source data  | 1 hours | high  | P1  |
| Get average travel times of road sections during different part of the day  | 20 hours | high | P2  |
| Get average travel times of road sections during different weather patterns  | 5 hours | medium | P2  |
| Get average travel times of road sections during weekend and weekdays  | 5 hours | medium | P2  |
| Find the optimum number of road inspectors  | 10 hours | medium | P3  |
| Implement fixed and moving road inspector  | 20 hours | medium | P4  |
| Analyze different incident types and characteristics |  | low |   |
| Visualize the data  | 30 hours | high | PO  |
| Make the data story  | 30 hours | high | PO  |