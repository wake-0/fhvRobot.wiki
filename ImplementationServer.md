## Server

The server is written in Java and uses the NetworkLibrary for the communication to the robo and the app. Each of these components is described in a own chapter (see TODO). The main tasks of the server are managing multiple roboters and apps, heartbeats between connected clients, steering the roboters, handling roboter sensordata and displaying the roboter camera view. Also the server is independent from all connected clients, which means it is fully autonomous. 

![](img/Server.jpg)\ 

Image TODO shows the server gui with all parts described above. The server is split in four packages: controllers, models, views and network. Each of these parts is described below.

### Controllers  
The controllers are responsible for displaying information from roboters and apps. So different types of controllers exist, controllers which are directly connected to the views (MainWindowController, AppTabPageController, RoboTabPageController, ...) and controllers which are responsible for handling server tasks (DriveController: used to drive with the robo, PersistencyController: used to persist some data on the server, ClientController: responsible for handling the connected clients, ...). 

### Domain
The models package contains domain specific classes like Client and Orientation3D. The client is the implementation of the IConfiguration from the NetworkLibrary. Orientation3D is responsible for displaying the robo sensor data in a graphical control.

### Views
The server consists of one view which displays the connected roboters, the connected apps, the sensor data from the roboters and the camera view. These parts are all own fxml files (AppTabPage, RoboTabPage, RoboView and MainWindow).

### Network
Parts of the network package are following classes: NetworkServer, MediaStreaming, Communication, Delegator, Sender and Receiver. The NetworkServer class contains for each communication (roboter, app) a Communication e.g. AppCommunication or RoboCommunication. The delegator is used for deciding which data from a communication should be delegated to another communication. It is like IPC from a operating system :D.

@kwallis

