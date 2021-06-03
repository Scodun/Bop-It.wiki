# Nearby

Nearby is libary from Google to communicate with nearby devices.
For more Information on Nearby visit [Nearby Homepage](https://developers.google.com/nearby)

## How does Nearby work in Bop-it

The topology used in Bop it is the Star-Topology. That means one device is the Host and every communication must pass through the host device.

![Star Topology](https://upload.wikimedia.org/wikipedia/commons/thumb/d/d0/StarNetwork.svg/440px-StarNetwork.svg.png)

Advantages:
* When user leaves mid-game the game will continue (if not host)
* Easy to join network because only one Host
* Easy communication for clients they only need to talk to host and host must broadcast
* Low workload on clients

Disadvantages:
* Single point of failure when host leaves.
* Heavy workload on Host

## How to communicate between devices

To communicate you must use the `NearbyPayload` Object. The `NearbyPayload` Object contains a Payload Type (int) and a Payload (String).
To send complex payloads it is recommended to convert the data to a JSON String using the `gson` libary. 

If new Methods are needed in the DataProvider also add them to the `DataProviderStrategy` and handle them in the `DataProviderContext`. For more Information on how these classes work see: [Strategy Pattern](https://refactoring.guru/design-patterns/strategy)

Payload Types:
```python
0... User Lobby Change 			//Send By Host, Recieved by All Clients, Payload: ArrayList<Users>
1... Game Countdown Start		//Send By Host, Recieved by All Clients
2... Game Start				//Send By Host, Recieved by All Clients, Payload: ArrayList<Users>
3... Minigame Start			//Send By Host, Recieved by All Clients, Payload: User, Minigame id (Who must do the game)
4... Minigame Completed(toHost)		//Send By Client who has to play,Recieved by Host, Payload: User, Win/Lost, Score
5... Minigame Completed(toClients)	//Send By Host, Recieved by All Client, Payload: User, Win/Lost, Score
6... Game End 				//Send By Host, Recieved by All Clients, when all Users lost except one,  Payload: ArrayList<Users>
7... Ready Question                     //Sent By Host, Received by all Clients
8... Ready Answer                       //Sent By Client, who is ready to start the game, Received by Host: Payload: true/false
```



### Example, sending all connected Users to all Clients (Only needed on Host device):

```java
private void sendOnlinePlayers() {
	//Check if Device is Host
	if(isHost) {
		Gson gson = new Gson();
		//Call lobbyListener for Host Device that it should update its users.
		lobbyListener.onUserLobbyChange(connectedUsers);
		
		//Create new bytes Payload with new NearbyPayload, type 0 and the connected users json
		Payload bytesPayload = Payload.fromBytes(gson.toJson(new NearbyPayload(0, gson.toJson(connectedUsers))).getBytes());
		//Get Connection Client and send Payload to all Users connected to this host, first parameter can also be a single Endpoint Id
		Nearby.getConnectionsClient(context).sendPayload(getConnectedUserIds(), bytesPayload);
	}
}
```


### To send data from client to Host you only have to change the EndpointId to hostEndpointId like:

```java
private void sendToHost() {
	Gson gson = new Gson();

	//Create new bytes Payload with new NearbyPayload, type 999 and null as data
	Payload bytesPayload = Payload.fromBytes(gson.toJson(new NearbyPayload(999, null)).getBytes());
	//Get Connection Client and send Payload to Host
	Nearby.getConnectionsClient(context).sendPayload(hostEndpointId, bytesPayload);
}
```



### Example, recieving Data from Host/Client, only a new case is needed to handle new PayloadType:
```java
private final PayloadCallback mPayloadCallback = new PayloadCallback() {
	@Override
	public void onPayloadReceived(@NonNull String s, @NonNull Payload payload) {
		//Get Bytes from Payload
		final byte[] receivedBytes = payload.asBytes();
		if (receivedBytes != null) {
			Gson gson = new Gson();
			//Parse NearbyPayload
			NearbyPayload po = gson.fromJson(new String(receivedBytes), NearbyPayload.class);
			Type type = new TypeToken<List<User>>() {}.getType();

			//Switch for every Payload Type
			switch (po.getType()) {
			case 0:
				lobbyListener.onUserLobbyChange(gson.fromJson(po.getPayload(), type));
                        break;
			case 1:
                        	lobbyListener.onGameCountdownStart();
                        break;
                    	case 2:
                        	contextListener.onGameStart(gson.fromJson(po.getPayload(), type));
                        	lobbyListener.onGameStart();
                        break;
			}
		}
	...
}
```