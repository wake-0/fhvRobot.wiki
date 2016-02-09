
## NetworkLibrary

The NetworkLibrary is used from the server project and the app project for the communication. The server also uses this project to communicate with the roboters and the GameServer.
Main part of this project is an abstract implementation of the defined network protocol.

### Technical implementation
Graphic TODO shows a simplified class diagram of the NetworkLibrary. It consists of LayerManagers which are responsible for handling the different OSI-Layers between Datalink-Layer and Application-Layer. The Application-Layer is handled in the project which uses the NetworkLayer project. All layers are combined in the CommunicationManager which handels the input of the received data (see code snippet TODO). The NetworkLibrary is also able to handle heartbeats. For the different layers the different pdus are implemented by using a decorator pattern.

![](img/NetworkLibrary-ClassDiagram.jpg)\ 

The following code snippet shows the received data handling from the CommunicationManager. First it crops the input data to the real input data (removes unused bytes which are added from the receive buffer). Second it creates the specific pdu for each layer e.g. the NetworkPDU for the Network-Layer. Third it takes the specific layer manager and let this manager handle the created pdu. If the specific layer manager can handle the pdu by it's own the handleDataReceived from the layer manager returns true. So the pdu is not handled by the layers above. 
```
public void readDatagramPacket(DatagramPacket packet, IDataReceivedHandler<ApplicationPDU> applicationHandler, IAnswerHandler answerHandler) {

  byte[] data = Arrays.copyOfRange(packet.getData(), 0, packet.getLength());
  
  // Network stack
  NetworkPDU network = PDUFactory.createNetworkPDU(data);
  if (network == null || networkManager.handleDataReceived(packet,network,answerHandler))
  { return; }

  TransportPDU transport = PDUFactory.createTransportPDU(network.getInnerData());
  if(transport==null||transportManager.handleDataReceived(packet,transport,answerHandler)) 
  { return; }
  ...
  ApplicationPDU application = PDUFactory.createApplicationPDU(presentation.getInnerData());
  if (application == null) 
  { return; }
  applicationHandler.handleDataReceived(packet, application, answerHandler);
}
```

### Usage of the NetworkLibrary
When the NetworkLibrary is used from a project it offers a handleDataReceived method with an ApplicationPDU so all Application-Layer specific logic can be added there (see code snippet below).
```
public boolean handleDataReceived(DatagramPacket packet, ApplicationPDU pdu, IAnswerHandler sender) {
  Client client = (Client) manager.getCurrentConfiguration();
  byte[] payload = pdu.getPayload();
  int command = pdu.getCommand();
  int flags = pdu.getFlags();
  
  if (command == Commands.CHANGE_NAME) {
    String name = new String(payload);
	client.setName(name);
    DatagramPacket datagram = DatagramFactory.createDatagramPacket(client, Flags.ANSWER_FLAG, Commands.CHANGE_NAME, name.getBytes());
	sender.answer(datagram);
  }
  ...
  return true;
}
```

