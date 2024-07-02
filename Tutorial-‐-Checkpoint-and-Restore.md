In this tutorial, we will learn how to implement the `checkpoint` and `restore` methods in any stateful `Replicable` application. As we have seen before, checkpointing helps to restore the latest state of an application upon recovery from a failure.

Since there can be many different ways to store state in such a `Replicable` application, the way we checkpoint and restore state also differs in each one. In this tutorial, we focus on implementing these methods for the following three ways of storing state:
1. In-memory state (similar to the `StatefulAdderApp` application we saw in Tutorial 2) 
2. State stored in file system
3. State stored in a database (like sqlite3, Cassandra, PostgreSQL, Redis etc.)

Before proceeding further, let's understand the utility we are trying to build through these stateful applications. The client `StringAppenderAppClient` ([StringAppenderAppClient.java](../../blob/3f0eacce573c55f97ad714cb559adaf2dd068197/src/edu/umass/cs/gigapaxos/examples/checkpointrestore/StringAppenderAppClient.java)) can be found in the directory `src/edu/umass/cs/gigapaxos/examples/checkpointrestore` and it sends a string in its request which it expects to get appended to an existing state i.e. "the text typed". Similar to keyboard typing, it sends the characters individually, but bigger strings can also be sent in its requests. The JSON format of these requests is as follows:
```
{
   "type": "type|backspace|newline|cleartext",
   "value": "sample text" //only in case of 'type'
}
```
Currently, characters are sent one by one to simulate a large number of requests, which enforces checkpoint creation in the application. The text to be typed is stored as the property `TEXT_TO_BE_ADDED` in the file [checkpointrestore.properties](../../blob/2c87a3792395d29dcf66f7be42d6ac5b9c0c6f48/conf/examples/checkpointrestore.properties) and can be modified. After all requests are successfully sent, an additional request is sent with an empty string to simulate a `read` operation, as the response is the currently "typed" text present in the state.

To run this file, the following command will be executed once the `Replicable` applications are up and running (upcoming in next sections):
```
bin/gpClient.sh -DgigapaxosConfig=conf/examples/checkpointrestore.properties edu.umass.cs.gigapaxos.examples.checkpointrestore.StringAppenderAppClient
```

## Part 1: In-memory State
So first we look at implementing a simple checkpoint and restore for an application storing an in-memory state. Just like `StatefulAdderApp` maintains a simple `total` state in its memory, the `StringAppenderInMemoryStateApp` ([StringAppenderInMemoryStateApp.java](../../blob/2c87a3792395d29dcf66f7be42d6ac5b9c0c6f48/src/edu/umass/cs/gigapaxos/examples/checkpointrestore/StringAppenderInMemoryStateApp.java)) keeps a `text` state in its memory. When it receives a request, it deciphers the JSON request to figure out the `type` of request and appends it to the `text` variable accordingly. Here is the appending operation in a nutshell:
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
In Gigapaxos, checkpointing happens once the number of requests getting logged reaches a certain threshold ([`CHECKPOINT_INTERVAL`](../../blob/bd262328c29b7c88d72f0a6517dd7fbae13c6723/src/edu/umass/cs/gigapaxos/PaxosConfig.java#L410)). Up to [`CHECKPOINT_INTERVAL`](../../blob/bd262328c29b7c88d72f0a6517dd7fbae13c6723/src/edu/umass/cs/gigapaxos/PaxosConfig.java#L410) requests, Gigapaxos maintains a log of the requests and their chronology. If a server replica crashes before this threshold is reached, Gigapaxos will rerun these requests once the server is up again, ensuring that it reaches the same state as others. However, suppose the number of simultaneous requests crosses the threshold mark of [`CHECKPOINT_INTERVAL`](../../blob/bd262328c29b7c88d72f0a6517dd7fbae13c6723/src/edu/umass/cs/gigapaxos/PaxosConfig.java#L410). In that case, it calls the `checkpoint()` method to save a checkpoint state of the application, and subsequently whenever the server crashes and recovers, the `restore()` method gets called to restore that saved checkpoint state into the server's state. Once the `restore()` method's execution is successful, Gigapaxos reruns the pending requests from that point (401st request onwards) to ensure the server's state matches with others.

The `checkpoint()` method returns a `String` which is supposed to be the current state we are trying to save. In the in-memory scenario, the `text` variable gets simply returned as it represents the current state at that point:
```
public String checkpoint(String name) {
    System.out.println("Checkpoint created");
    return this.text;
}
```

The `restore()` method receives the same string that `checkpoint()` returned, as an argument to restore the state. In the in-memory scenario, `this.text` is simply assigned this value and Gigapaxos takes care of further updation with its request logs:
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
1. Run the servers for the first time using the following command:
```
bin/gpServer.sh -DgigapaxosConfig=conf/examples/checkpointrestore.properties start all
```
2. Once the servers are up and running, run the client (using the command given just before this section)
3. Once the client run is successful, restart one of the servers using the following command:
```
bin/gpServer.sh -DgigapaxosConfig=conf/examples/checkpointrestore.properties restart CheckpointAR2
```
4. Notice the log `"Restoring using the last saved checkpoint"` in the logs as it restores the saved checkpoint state.
5. In the client `StringAppenderAppClient`, comment lines 58-62 to ensure only one read request is sent. Modify line 33 to direct the request to server `CheckpointAR2` as we are interested in seeing the state of the restarted server only. Run it again and match the response with the previous one.
6. In order to visualise the process a bit more, we can add more logs to methods:
   * Add a print statement in `checkpoint()` to output `this.text` just before returning.
   * Add a print statement in `restore()` to see the value of the `state` argument. It should match.
   * Another print statement can be added to the `execute()` method to see current state after every request. This will show the incrementing state and how it starts from checkpoint, in a fine-grained manner

A more aggressive way of seeing checkpointing and restoring in action will be to crash one of the servers while the requests are being sent. Make sure to clear the state before proceeding using the `clear all` command
1. Modify line 33 in `StringAppenderAppClient` to direct all the requests to server `CheckpointAR0` so that killing another server won't affect the run.
2. Run the servers and then the client using the above-given commands. Keep an eye on the request numbers lining up in the logs
3. Once it crosses the #400 (which is the value of [`CHECKPOINT_INTERVAL`](../../blob/bd262328c29b7c88d72f0a6517dd7fbae13c6723/src/edu/umass/cs/gigapaxos/PaxosConfig.java#L410)) mark, stop Server 2 using the below command and wait for the client to complete requests:
```
bin/gpServer.sh -DgigapaxosConfig=conf/examples/checkpointrestore.properties stop CheckpointAR2
```
4. Start Server 2 and notice how checkpoint saving helps the state get restored up to request #400 and then Gigapaxos runs requests #401 to #717

## Part 2: State in File System
Consider storing the same state in a `.txt` file (i.e. writing text to a file). This time storing the state is a bit different, as we deal with files. In the application `StringAppenderFileSystemStateApp` ([StringAppenderFileSystemStateApp.java](../../blob/2c87a3792395d29dcf66f7be42d6ac5b9c0c6f48/src/edu/umass/cs/gigapaxos/examples/checkpointrestore/StringAppenderFileSystemStateApp.java)), a different file is maintained for each server (file name is stored in `this.currentStateFilename`). Gigapaxos feeds the server name in the constructor `StringAppenderFileSystemStateApp()` as args[0], which is used to name the file. The text files containing the state are stored in the directory `helperfiles/current_state`. This is also configured as the property `CURRENT_STATE_DIR` in [checkpointrestore.properties](../../blob/2c87a3792395d29dcf66f7be42d6ac5b9c0c6f48/conf/examples/checkpointrestore.properties) and can be changed.
The application takes the same requests as its in-memory counterpart. However, it processes them differently so that the final `text` is written to the file `currentStateFilename` instead of storing it in a variable.

In this way, the `checkpoint()` method will also read the value from the text file at that moment, and return it as a string, as shown below:
```
public String checkpoint(String name) {
   Path statePath = Paths.get(currentStateFilename);
   String checkpointStr = "";
   try {
       if (!Files.exists(statePath)) {
            return "{}";
       }
       checkpointStr = Files.readString(statePath);
   } 
   catch (Exception e) {
       e.printStackTrace();
   }
   System.out.println("Checkpoint created");
   return new JSONObject(Map.of("fileName", currentStateFilename, "data", checkpointStr)).toString();
}
```
The take-away here is that current data in the file system needs to be encoded into a JSON along with the filename to ensure the correct file is written upon restoration. The `JSONObject` library provides a lot of flexibility in JSONifying various kinds of data and then converting it into a String, which is the underlying requirement for checkpoint operation.

In the `restore()` method, the same JSON string gets converted back into a JSONObject and the encoded data is extracted into its original form and written to the file system. Note that the file (received in the JSON) is "truncated" first and then the saved state is written to the empty file. 
```
    public boolean restore(String name, String state) {
        if (state == null || state.equals(Config.getGlobalString(PaxosConfig.PC
                .DEFAULT_NAME_INITIAL_STATE)))
            return true;
        try {
            System.out.println("Restoring using the last saved checkpoint");
            JSONObject jsonObject = new JSONObject(state);
            currentStateFilename = jsonObject.getString("fileName");
            Path statePath = Paths.get(currentStateFilename);
            Files.write(statePath, jsonObject.getString("data").getBytes(), StandardOpenOption.TRUNCATE_EXISTING);
        } catch (Exception e) {
            e.printStackTrace();
        }

        return true;
    }
```
Please note that the case of an empty saved state is taken care of as well. Following are the steps to run this application successfully and observe how checkpoint and restore work:
1. Make sure to clear the existing state using the below command:
```
bin/gpServer.sh -DgigapaxosConfig=conf/examples/checkpointrestore.properties clear all
```
2. Comment Line 1 in `checkpointrestore.properties` and uncomment Line 2 to enable `StringAppenderFileSystemStateApp` as the application for replica servers.
3. Run the servers and then run the client `StringAppenderAppClient` (undo the changes made in Part 1). Three files are created in the directory `helperfiles/current_state` namely `CheckpointAR0.txt`, `CheckpointAR1.txt` and `CheckpointAR2.txt`. Verify that all of them contain the same text.
4. Repeat Step 3 in Part 1 i.e. restart `CheckpointAR2`. Quickly open `CheckpointAR2.txt` and the partial text can be seen, saved at checkpoint i.e. up to request #400. Upon refreshing the file, the remaining text is populated as well, matching with the other two files

## Part 3: State in a Database (PostgreSQL)
This is the most common scenario since most applications use a database to store their states. For this tutorial, PostgreSQL is being used as the application's DB, but feel free to use the database of your choice. This tutorial assumes that PostgreSQL is installed and set up in the local machine and can be readily accessed on Port 5432. In the application `StringAppenderDBStateApp` ([StringAppenderDBStateApp.java](../../blob/2c87a3792395d29dcf66f7be42d6ac5b9c0c6f48/src/edu/umass/cs/gigapaxos/examples/checkpointrestore/StringAppenderDBStateApp.java)), each server maintains a separate table in the schema, namely `text_<replica-name>`. For example, `CheckpointAR0` uses the table `text_checkpointar0`, where replica-name is obtained from constructor args (similar to Part 2). The connection URL and credentials for PostgreSQL are available in [checkpointrestore.properties](../../blob/2c87a3792395d29dcf66f7be42d6ac5b9c0c6f48/conf/examples/checkpointrestore.properties) which can be modified according to the user's local machine. Once a server boots up, the table is created (if it is not present) and `this.tableName` is set to the corresponding table name (similar to Part 2 where file name was also stored as a variable). The table has four columns - `id`, `type`, `value`, `final_result`.

In this application, the state is saved in the form of audit records in the table i.e. after every request is executed, the cumulative text is saved in the `final_result` column. Therefore the latest record will automatically contain the most updated text from the client.
When a request is received, the application retrieves the latest record i.e. the one with the highest `id` (for the first request, `id` = 0) and appends the request's value to its `final_result's` value (for the first request, `final_result`=`""`). It then inserts a new record with the updated text and incremented `id`.

For such an application, storing cumulative value of the state in a column helps in checkpointing, since we only need to retrieve the latest record while saving the checkpoint as it contains the updated value of final text and previous records can be skipped:
```
    @Override
    public String checkpoint(String name) {
        String insertStatement = "";
        try {
            ResultSet resultSet = connection.createStatement()
                    .executeQuery(String.format("select * from %s order by id desc limit 1;", tableName));
            while (resultSet.next()) {
                int id = resultSet.getInt("id");
                String type = resultSet.getString("type");
                Optional<String> value = Optional.ofNullable(resultSet.getString("value"));
                String currFinalText = resultSet.getString("final_result");
                insertStatement =
                        value.map(v -> String.format("INSERT INTO %s (id, type, value, final_result) " +
                                        "values (%d, '%s', '%s', '%s');", tableName, id, type, v, currFinalText))
                                .orElse(String.format("INSERT INTO %s (id, type, final_result) " +
                                        "values (%d, '%s', '%s');", tableName, id, type, currFinalText));
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
        System.out.println("Checkpoint created");
        return new JSONObject(Map.of("tableName", this.tableName, "data", insertStatement)).toString();
    }
``` 
As can be seen, checkpointing in a DB-based stateful application means saving INSERT statements. Due to above-mentioned fact, in this case we only need to save one INSERT query which ensures the latest state (i.e. final text) is restored. However, this need not be the case in most applications, where we need to save the entire table's state at the time of checkpoint. For such scenarios, `checkpoint()` will return a `JSONArray` containing a list of such INSERT statements in the correct order to ensure the entire table is restored up to the checkpoint instance upon recovery.  

Restoring also happens similarly, as the `JSONObject` is deciphered from the `state` argument and the insert query is extracted. Just like we saw in the file system scenario, the table is first truncated and then the insert queries are run.
```
    public boolean restore(String name, String state) {
        if (state == null || state.equals(Config.getGlobalString(PaxosConfig.PC
                .DEFAULT_NAME_INITIAL_STATE))) {
            return true;
        }
        try {
            System.out.println("Restoring using the last saved checkpoint");
            JSONObject jsonObject = new JSONObject(state);
            String tableName = jsonObject.getString("tableName");
            String insertQuery = jsonObject.getString("data");
            this.tableName = tableName;
            connection.createStatement().executeUpdate(String.format("TRUNCATE %s;", tableName));
            connection.createStatement().executeUpdate(insertQuery);
            return true;
        } catch (Exception e) {
            e.printStackTrace();
            return false;
        }
    }
```

1. Ensure that PostgreSQL is up and running. [Here](https://reverie.cs.umass.edu/courses/645/s2024/Installation.html) is a guide to setup Postgres in your local machine.
2. Comment Line #1 and #2 in [checkpointrestore.properties](../../blob/2c87a3792395d29dcf66f7be42d6ac5b9c0c6f48/conf/examples/checkpointrestore.properties), uncomment Line #3 to ensure `StringAppenderDBStateApp` is used for running the servers.
3. Repeat Step 1 and 3 from Part 2. Once the servers are up, verify that there are three tables in postgres (using `psql` CLI), namely `text_checkpointar0`, `text_checkpointar1`, `text_checkpointar2`. You can use the following command:
```
select * from information_schema.tables;
```
4. Once the client run is successful, check the count in each table. It should be equal to the number of requests sent by the client. Also verify the latest record in each table, where the value of `final_result` should be equal to the entire cumulative text sent by the client:
```select * from text_checkpointar0 order by id desc limit 1;```
5. Repeat Step 3 from Part 1 i.e. restarting CheckpointAR2. Once restoring is successful, check the count in `text_checkpointar2`. It would equal `<No of Requests> - CHECKPOINT_INTERVAL + 1`. While the number of records is not the same as the other two tables, the latest record is the same for all three tables, which is crucial in such auditing tables. In other cases, where we checkpoint the entire table state instead of the topmost record, the entire tables would match upon restoration. 


## Part 4: Checkpoint-Restore for binary data
Since the state can be of any type, we should also know how to work with general data i.e. binary data. Unlike Part 2 where we worked with `.txt` files, usually applications would have to work with different kinds of files like audio, images etc. which can be handled in an application by converting them into binary data (byte arrays). In this example, we have a new client called `ImageSaverAppClient` ([ImageSaverAppClient.java](../..//blob/3f0eacce573c55f97ad714cb559adaf2dd068197/src/edu/umass/cs/gigapaxos/examples/checkpointrestore/ImageSaverAppClient.java)) which sends an image in its request and expects the server to save the image in its file system. The server application `ImageSaverApp` ([ImageSaverApp.java](../../blob/3f0eacce573c55f97ad714cb559adaf2dd068197/src/edu/umass/cs/gigapaxos/examples/checkpointrestore/ImageSaverApp.java)) performs the "image-saving" similar to `StringAppenderFileSystemStateApp` as it maintains the file `image_<serverId>.jpg` in its file-system which is overwritten after every request is executed so that it shows the latest "saved image".

For this example, the client is configured to send exactly [`CHECKPOINT_INTERVAL`](../../blob/bd262328c29b7c88d72f0a6517dd7fbae13c6723/src/edu/umass/cs/gigapaxos/PaxosConfig.java#L410) requests so that a checkpoint is created exactly after the last request is executed. In each request, the client chooses randomly from a pool of 5 images (present in directory `/helperfiles/image_pool/`, configurable through property `imagePoolDir`), reads as a byte array and sends it over (using `Base64.encoder()`). The server receives this request, decodes this image into a byte array and overwrites it into the file `image_<serverId>.jpg`.

Since checkpointing can only be performed using strings, such binary files need to be encoded into a string first, which can be returned in the `checkpoint()` method. The `ISO-8859-1` encoding provides a convenient interface to encode a byte array into a string and decode it back into a byte array. Here is how the `checkpoint()` method performs such encoding and saves the state:
```
public String checkpoint(String name) {
 try {
   byte[] image = Files.readAllBytes(this.fileName);
   System.out.println("Checkpoint created");
   return new String(image, StandardCharsets.ISO_8859_1);
 } catch (IOException e) {
   throw new RuntimeException(e);
 }
}
```
The `new String(<byte_arr>, StandardCharsets.ISO_8859_1)` returns the encoded string and can be used to easily checkpoint a binary state in Gigapaxos. The `restore()` method performs a corresponding decoding to save the latest file present at the time of checkpointing in the file system, upon restoration:
```
    public boolean restore(String name, String state) {
        try {
            System.out.println("Restoring using the last saved checkpoint");
            byte[] image = state.getBytes(StandardCharsets.ISO_8859_1);
            Files.write(this.fileName, image);
            return true;
        } catch (Exception e) {
            e.printStackTrace();
        }
        return false;
    }

```
`getBytes(StandardCharsets.ISO_8859_1)` gives the corresponding byte array from an encoded string which is then saved into the file.

To see this in action, perform the following steps:
1. Make sure to stop all servers and clear the existing state using the `stop all` and `clear all` commands.
2. Comment lines 1-3 and uncomment line 4 in `checkpoint.properties` to enable `ImageSaverApp` as the server application. Start the servers using the `start all`
3. Once the servers are up, run the client using the command below:
```
bin/gpClient.sh -DgigapaxosConfig=conf/examples/checkpointrestore.properties edu.umass.cs.gigapaxos.examples.checkpointrestore.ImageSaverAppClient
```
4. Notice the request numbers piling up. You can check the `helperfiles/saved_images` folder, containing the three files (named `image_CheckpointAR0.jpg` etc.). 
5. Once request #399 is completed, notice the log "Checkpoint created" on the server terminal. Keep note of the final images populated in the `helperfiles/saved_images` folder, they all should be identical. This is the checkpoint state and since there are no more requests, upon restoration, this image should persist as the final state.
6. Delete the file `image_CheckpointAR2.jpg` and restart the server `CheckpointAR2`. Notice that the file re-emerges with the same image as before (you can also delete all the files and restart all the servers). Notice that there is no re-running of requests from Gigapaxos and the saved checkpoint state is used to restore the state.