# SquareTree
SquareTree is a Java library to create packet traffic of customized nodes and modules at the server-side. The application consists of several parts.

* [SquareTree-Connector](https://github.com/APICodeYT/SquareTree/wiki/SquareTree---Connector) (client connect to server)
* SqareTree-Network (network library)
* [SqareTree-Server](https://github.com/APICodeYT/SquareTree/wiki/SquareTree---Server) (Server application)

![image](https://user-images.githubusercontent.com/69166882/176626630-c422384d-bf06-4634-b1f7-33529e4ebbce.png)

### Custom packet

```java
//require packet link
//the type must not be used in any other packet
@PacketLink(type = 3000)
public class PacketChatMessage extends Packet<EmptyResponse> {

  private String message;

  //it require empty constructor
  public PacketChatMessage() {

  }

  public PacketChatMessage(String message) {
    this.message = message;
  }

  @Override
  public void serialize(DataSerializer serializer) {
    serializer.writeString(message, StandardCharsets.UTF_8);
  }

  @Override
  public void deserialize(DataDeserializer deserializer) {
    message = deserializer.readString(StandardCharsets.UTF_8);
  }

  @Override
  public EmptyResponse getDefaultResponse() {
    return new EmptyResponse();
  }
}

```






