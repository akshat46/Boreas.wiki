The Event system in Boreas is an architecture implemented to aid any part of the app that requires a certain information from a data source as soon as the data is available at the source. For example: 

`ChatActivity` is the one that handles everything chat related. This activity needs real time data(chat messages) from the connection handler, whether it be an online message or offline message. Instead of having the chatActivity poke database every few seconds, with events the database endpoints can trigger an `Event` for incoming chat message which can be heard by all the subscriber of this specific event. 

This was implemented using observer pattern. 

<p align="center"><img src="https://github.com/akshat46/boreas/blob/master/assets/observerpattern.png" width="500"></p>

## Event IDs: 

Each event instance is identified by the `id` of the event it represents. All the `id`s are predefined and only one instance with a given `id` is allowed. Following are the ids being used in the app: 

| Name | Description | 
| --- | --- | 
| chat_messages | new chat message |
| user_added | a user added to contacts/potential contacts |
| user_removed | user removed from contacts/potential contacts |
| neighbor_response | Part of offline messaging. This event is triggered when a direct neighbor's device has replied to the request to send list of their neighbors. Essentially, when a one of the neighbor's neighbors list is received. |
| radioconnected | when radio device has connected via bluetooth |
| radiodisconnected | when radio device disconnects|

## Usage

``` java 
// Listener 
// The class must be implementing EventListener interface
Event event = Event.get(Event.CHAT_MSSG); // get Event instance
event.addListener(this); // subscribe current class as a listener. 

public void EventTriggered(){
   // catch event here. this function is part of EventListener implementation
}

// Emitter
/* 
Initially we thought any class triggering an event 
will implement EventEmitter interface. However, in 
current Boreas codebase the EventEmitter interface is 
empty since we never ran in a case where emitter(s) 
required a common property. 
*/
Event event_chat = Event.get(Event.CHAT_MSSG);
event_chat.trigger();
```

## Important Attributes

| Name | Type | Description | 
| --- | --- | --- | 
| `listeners` | `List<EventListener>` | list of listeners for a specific event |
| `event_id` | `String` | ID of event instance |
| `trigger()` | `Function` | function called by `EventEmitter` to trigger this event |

Event Class and interfaces in [/Events](https://github.com/akshat46/Boreas/tree/master/app/src/main/java/com/sjsu/boreas/Events)