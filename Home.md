Welcome to the iOSChatApp wiki!

The development of the app is an exercise for getting to know best practices regarding architectural patterns

There are many options for architectures that improves the MVC pattern: MVP, MVVM, VIPER. The have differences but share a common principles that can be used regardless of the complexity of the project. The man idea is the separation of concerns.
Just as a generalization, we can identify 3 main Layers of an app:
1) The View/UX: This part concern is only about UX and user input. 
It is responsible for receive user interaction and envelop these signals into a communication format available to distribute to other layers.
Because the navigation also is considered part of the UX. We can add in here the entity know in Viper as Router. Which is the responsible of controlling the workflow of the app. Dependency injection can be better implemented as well.


2) The ViewModel/ Presenter: This is the middle part, here is where the business logic resides. It is in charge of the traffic control between input and outputs. 

3) The model/ The Interactor: This is the part where the data is storage/received. Data comes from many sources, whether is a Web API or a local database, the information needs classes that can organize its accommodation as well as order the information to be transmitted to other layers. 

These 3 layers need to be in constant communication. There no such thing as one fit solution to address this communication, but one interesting solution is the DataBinding using libraries like Rx. Reactive programming is more than just data binding, but these pattern in combination with the rest of the layers offers a powerful Minimum Viable Architecture module that can be used as a starting point to scale more complex solutions.

