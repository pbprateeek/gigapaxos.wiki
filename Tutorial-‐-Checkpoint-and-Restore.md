In this tutorial, we will learn how to implement the `checkpoint` and `restore` methods in any stateful `Replicable` application. As we have seen before, checkpointing helps to restore the latest state of an application upon recovery from a failure.

Since there can be many different ways to store state in such a `Replicable` application, the way we checkpoint and restore state also differs in each one. In this tutorial, we focus on how to implement these methods for the following three ways of storing state:
1. In-memory state (similar to the `StatefulAdderApp` application we saw in Tutorial 1) 
2. State stored in file system
3. State stored in a database (like sqlite3, Cassandra, PostgreSQL, Redis etc.)

Before proceeding further, let's understand the utility we are trying to build through these stateful applications. The client `StringAppenderAppClient` ([StringAppenderAppClient.java](https://github.com/pbprateeek/gigapaxos/blob/2c87a3792395d29dcf66f7be42d6ac5b9c0c6f48/src/edu/umass/cs/gigapaxos/examples/checkpointrestore/StringAppenderAppClient.java)) can be found in the directory `src/edu/umass/cs/gigapaxos/examples/checkpointrestore` and it sends a string in its request which it expects to get appended to an existing state i.e. "the text typed". Similar to keyboard typing, it sends the characters individually, but bigger strings can also be sent in its requests. The JSON format of these requests is as follows:
```
{
   "type": "type|backspace|newline|cleartext",
   "value": "sample text" //only in case of 'type'
}
```
Currently, characters are sent one by one to simulate a large number of requests, which enforces checkpoint creation in the application. The text to be typed is stored as the property TEXT_TO_BE_ADDED in the file [checkpointrestore.properties](https://github.com/pbprateeek/gigapaxos/blob/2c87a3792395d29dcf66f7be42d6ac5b9c0c6f48/conf/examples/checkpointrestore.properties) and can be modified. After all requests are successfully sent, an additional request is sent with an empty string to simulate a `read` operation, as the response is the currently "typed" text present in the state.

To run this file, the following command will be executed once the `Replicable` applications are up and running (upcoming in next sections):
```
bin/gpClient.sh -DgigapaxosConfig=conf/examples/checkpointrestore.properties edu.umass.cs.gigapaxos.examples.checkpointrestore.StringAppenderAppClient
```

## Part 1: In-memory State
So first we look at implementing a simple checkpoint and restore for an application storing an in-memory state. Just like `StatefulAdderApp` maintains a simple `total` state in its memory, the StringAppenderInMemoryStateApp ([StringAppenderInMemoryStateApp.java](https://github.com/pbprateeek/gigapaxos/blob/2c87a3792395d29dcf66f7be42d6ac5b9c0c6f48/src/edu/umass/cs/gigapaxos/examples/checkpointrestore/StringAppenderInMemoryStateApp.java)) keeps a `text` state in its memory. When it receives a request, it deciphers the JSON request to figure out the `type` of request and appends it to the `text` variable accordingly. Here is the appending operation in a nutshell:
```
switch (typeOfReq) {
     case "type":
        this.text += jsonObject.getString("value");
        break;
     case "backspace":
        this.text = this.text.substring(0, this.text.length() - 1);
        break;
     case "newline":
        this.text += System.lineSeparator();
        break;
     case "cleartext":
        this.text = "";
        break;
}
```
In Gigapaxos, checkpointing happens once the number of requests getting logged reaches a certain threshold (400). Up to 400 requests, Gigapaxos maintains a log of the requests and their chronology. If a server replica crashes before this threshold is reached, Gigapaxos will rerun these requests once the server is up again, ensuring that it reaches the same state as others. However, suppose the number of simultaneous requests crosses the threshold mark of 400. In that case, it calls the `checkpoint()` method to save a checkpoint state of the application, and subsequently whenever the server crashes and recovers, the `restore()` method gets called to restore that saved checkpoint state into the server's state. Once the `restore()` method's execution is successful, Gigapaxos reruns the pending requests from that point (401st request onwards) to ensure the server's state matches with others.

The `checkpoint()` method returns a `String` which is supposed to be the current state we are trying to save. In the in-memory scenario, the `text` variable gets simply returned as it represents the current state at that point:
```
public String checkpoint(String name) {
    System.out.println("Checkpoint created");
    return this.text;
}
```

The `restore()` receives the same string that `checkpoint()` returned, as an argument to restore the state. In the in-memory scenario, `this.text` is simply assigned this value and Gigapaxos takes care of further updation with its request logs:
```
public boolean restore(String name, String state) {
    if (state == null || state.equals(Config.getGlobalString(PaxosConfig.PC.DEFAULT_NAME_INITIAL_STATE))) {
      this.text = "";
    } 
    else {
      System.out.println("Restoring using the last saved checkpoint");
      this.text = state;
    }
    return true;
}
```
Please note that the `restore()` method gets called once the server is up. If it doesn't have a saved checkpoint, that means it is up for the first time. In this case, the argument `state` is an empty JSON string (`"{}"`), which is handled in the `if` condition (nothing happens).

To see checkpoint and restore in action, perform the following steps:

