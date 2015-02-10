## About the project

A multimodal trip planner incorporated multi criterion optimization algorithms in the application. This trip planner provides a simple user interface, where user can enter their source city, destination city followed by set of preferences like AC/Non-AC, Sleeper or Recliner, cost over time or time over cost. These preferences will be analyzed by a program running on the server side using the implemented standard multicriterion algorithms to return the best package according to user's preferences.


## Background of work 

An implementation of trip planner on Hadoop using HBase and Memcached, along with optimization algorithms like weighted sum and chebyshev optimization techniques has been done. Hadoop is used so that tuples in a batch can be analyzed in parallel using Map-Reduce technique. HBase and Memcached is used to provide low la and high throughput in formulation of the result. Preferences of various sorts are provided by the user and multi criteria analysis is done by the Map Reduce program running in the back end using the implemented standard mulit criterion algorithms to return the best package according to user's preferences.


## Implementation details

### Software Architecture: 
**Model-View-Presenter**
Model-View-Presenter is a user interface architectural pattern engineered to facilitate automated unit testing and improve the separation of concerns in presentation logic
The model is an interface defining the data to be displayed or otherwise acted upon in the user interface.
The view is a passive interface that displays data (the model) and routes user commands (events) to the presenter to act upon that data.
The presenter acts upon the model and the view. It retrieves data from repositories (the model), and formats it for display in the view.

### Technologies used :
IFML, UML to design use case and class diagrams HTML CSS JavaScript to implement the front end PHP and MySQL to implement back end

### Algorithms in the backgend:
Multi criterion optmization Algorithms
 