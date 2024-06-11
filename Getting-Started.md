# Getting Started
If you're new to using the API and don't know where to begin, this guide will help you get started

*(If you are lazy just search for [Q])*

**Here is your introduction**

## 1.Starting the API
To start and use the API, you have to create an instance
of the class `Ts3ServerQuery`
*(from net.devcube.vinco.teamspeakapi.query)*.

Then use the `connect` method to connect the query
with your TeamSpeak server, by providing the needed
information and catching the exceptions.

**Like:**

```java
public class Test {
    
    public static void main(String[] args) {
        Ts3ServerQuery query = new Ts3ServerQuery();
        try {
            query.connect("hostname", 10011, "Username", "Password", 1, "Ts³-Bot", 1);
        } catch (IOException | QueryLoginException e) {
            e.printStackTrace();
        }
        query.stopQuery();
    }
}
```
To **stop** the **API** (*Query*), just use the `stopQuery()` method.

**Now you have successfully started and stopped the API.**

[**Q**] But how to use it for automation on TeamSpeak?

[**A**] **Solution**: Use the Event-Management-System to execute code, when events are triggered.

If you want to know how to use the API in general, skip to **3. Using the API**.  

## 2.Event Management

You can register an event using the `EventManager` class, you can
find it in the `Ts3ServerQuery` Class with the method `getEventManager`.
This class contains all methods used in the Event-System.
To **register** an event use the `registerEvent` method, or if
you know what are you doing use the `addTs3Listener` method.

[**Q**] But what is this `TsListener` class?

To use this you have to decide which type of Event-Calling you want,
new or old one.

[**Q**] Should I use the **Old** One or the **New** One?

You can choose which one you want, the difference is only in the Code style.

Be aware that the **new** one is set as **Default**, to change
this Setting use the `QueryConfig` class and change the type to your preferred one.
By using the method `setEventCallType()` in the `QueryConfig` class. 
Which you can find in the `Ts3ServerQuery` class by using `getConfig()`.

### A. Using the Old Event System
To use the Old EventSystem you need a separate class which implements the
`TsEvent` *(from net.devcube.vinco.teamspeakapi.api.api.event)*.
First, use you IDEA to create all needed methods.

**At this point your Code should look like this:**

```java
public class ExampleEventOld implements TsEvent {

	@Override
	public void onChannelCreate(ChannelCreateEvent arg0) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void onChannelDeleted(ChannelDeletedEvent arg0) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void onChannelDescriptionChanged(ChannelDescriptionEditedEvent arg0) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void onChannelEdit(ChannelEditedEvent arg0) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void onChannelPasswordChanged(ChannelPasswordChangedEvent arg0) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void onClientJoin(ClientJoinEvent arg0) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void onClientLeave(ClientLeaveEvent arg0) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void onClientMove(ClientMoveEvent arg0) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void onPrivilegeKeyUsed(PrivilegeKeyUsedEvent arg0) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void onServerEdit(ServerEditedEvent arg0) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void onTextMessage(TextMessageEvent arg0) {
		// TODO Auto-generated method stub
		
	}

	@Override
	public void onChannelMoved(ChannelMovedEvent arg0) {
		// TODO Auto-generated method stub
		
	}

}
```

Now you can replace every "arg0" to a more precise value name.

Second use these value name
to get the information provided by the Event in the method.
Third use these event specific methods and the
general API (see **3. Using the API**).

At last, you register your separated class with the `registerEvent` method
in the `EventManager`, *(in this Example ExampleEventOld)* and now it is done!

[**Q**] But what is if I don't want to implement all methods in one class?

**Solution:** Create a class that extends from the `TsEventAdapter` class
*(also from net.devcube.vinco.teamspeakapi.api.api.event)*.
Then you can override the methods you want to use and place your Code in there or you could
create a separate class for each event as you like.

**By now Code should look like this:**
```java
public class OtherExampleEventOld extends TsEventAdapter {

	@Override
	public void onClientJoin(ClientJoinEvent e) {
		
	}
	
	@Override
	public void onClientLeave(ClientLeaveEvent e) {
		
	}
}
```

At last, you register your separated Class in the `registerEvent` method
in the `EventManager`, *(in this Example OtherExampleEventOld)* and now you have it done!

### B. Using the New Event System
It is nearly the same as using the Old Event System.

At first, create a class that extends from the `TsEventAdapter` class
*(also from net.devcube.vinco.teamspeakapi.api.api.event)*.

But then do not override the given methods, just create a **new** method
with your favourite **Method name**.

Now, you have to set an `EventHandler`annotation, this is done
by setting an `@EventHandler`*(also from net.devcube.vinco.teamspeakapi.api.api.event)* before your method, 
just like the @Override Annotation.
To select which event you want to use, just set it as an argument for the method.

**Then your Code should look like this:**
```java
public class ExampleEventNew extends TsEventAdapter {

	@EventHandler
	public void testClientJoin(ClientJoinEvent event) {
		
	}
}
```
You can repeat this Process for all Events, just by changing the Argument
to any **EventClass** *(from net.devcube.vinco.teamspeakapi.api.api.events)*.

At last, register your separated Class in the `registerEvent`Method
in the `EventManager`*(in this Example ExampleEventNew)* and it is finished!

## 3.Using the API
### A. Ts3SyncAPI
Everything you should use is in `Ts3SyncAPI` class 
*(from net.devcube.vinco.teamspeakapi.api.sync)* by using the
`getSyncAPI()` method, or in the `Ts3AsyncAPI` class *(from net.devcube.vinco.teamspeakapi.api.async)* 
by using `getAsycAPI()` method, both from the `Ts3ServerQuery` class.

You can only use these methods also after connecting to the virtual server.
There are plenty of methods that require no arguments. Or methods which
need arguments, but you can get these arguments from Events

Example: use getChannels(), then for each Channel
use getChannelInfo().

Let us assume you want to do something when a user joins, by using
the JoinEvent in the EventSystem, to do so you have the full access to methods from this event class.
With `getClientID()` in the `ClientJoinEvent`-Class you can get the ID of the client, which joined to the server.
The method `getClient(clientID)` from `Ts3SyncAPI` class, provides all information
about the client, **note: this getter can be null if the ClientID is invalid**.
To prevent this, just use `getClientInfo(clientID)` from the `Ts3SyncAPI` Class
and **catch the Exception**, which is called when the client is **null**.

If you want more information about the channel, just use the `getChannelInfo()`
method.

If you want to poke the client, just use the `pokeClient()` method.
Or to move the client, use the 'moveClient' method.


**By now, your Code could look like this:**

```java
public class OtherExampleEventOld extends TsEventAdapter {

    @Override
    public void onClientJoin(ClientJoinEvent e) {
        Ts3SyncAPI api = e.getSyncAPI();

        // "normal" Method of getting a Client
        ClientInfo client = api.getClient(e.getClientID());

        try {
            //save Method of getting a Client
            ClientInfo sameClient = api.getClientInfo(e.getClientID());
        } catch (UnknownClientInfoException e1) {
            //Exception handling if Client is null
        }

        for (int serverGroups : e.getClientServerGroups()) {
            System.out.println("Client " + client.getName() + " has Servergroup: " + serverGroups);
            ServerGroupInfo serverGroup = api.getServerGroupByID(serverGroups);
            System.out.println("Servergroup name is: " + serverGroup.getName());
        }

        ChannelInfo currentChannel = api.getChannel(e.getTargetChannelID());
        System.out.println("Client is in Channel " + currentChannel.getChannelID());
        System.out.println("Channelname is: " + currentChannel.getName());

        api.pokeClient(client, "Message");
        api.moveClient(client, 0);
        api.addClientToServerGroup(10, client);
        api.removeClientFromServerGroup(10, client);
        api.kickClientFromChannel(client, "Reason");
        api.kickClientFromServer(client, "Reason");
    }
}
```
### B. Ts3BasicAPI

[**Q**] What is the Ts3BasicAPI class?

The `Ts3BasicAPI` class, found in the package `net.devcube.vinco.teamspeakapi.api.sync`, is designed to provide a simplified interface for interacting with the TeamSpeak API. It offers methods that use only primitive data types and features minimal method overriding, making it an ideal starting point for beginners.

[**Q**] Relationship between Ts3BasicAPI and Ts3SyncAPI

The `Ts3SyncAPI` class extends the `Ts3BasicAPI` class. This means that every method in `Ts3SyncAPI` builds upon the methods provided by `Ts3BasicAPI`. The `Ts3SyncAPI` class primarily serves as an extension, offering methods with different argument lists to cater to various needs. It simplifies the method signatures by reducing the number of arguments, as some are often unnecessary.

By starting with `Ts3BasicAPI`, you can familiarize yourself with the core functionalities before exploring the more advanced capabilities offered by `Ts3SyncAPI`.
## 4. List of things you should only touch if you know what you are doing
- Ts3ServerQuery.debug()
- **Anything** in the QueryReader Class (because it sends and receives Packets)
- **Anything** in the QueryWriter Class
- **Anything** in the KeepAliveThread Class (because it keeps the Query connected)