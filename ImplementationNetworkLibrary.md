
## NetworkLibrary

The NetworkLibrary is used from the server project and the app project for the communication. The server also uses this project to communicate with the roboters and the GameServer.
Main part of this project is an abstract implementation of the defined network protocol.

### Technical implementation
![](img/NetworkLibrary-ClassDiagram.jpg)\ 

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

@blackjack92

