In this tutorial, we will learn how to implement the checkpoint and restore methods for stateful Replicable applications where the safety-critical state is very large, i.e., unable to fit in memory. As seen in previous tutorials related to checkpoint and restore, Gigapaxos uses a string value to pass on checkpoint states between the two methods. We have also seen that applications that use a database to store states, implement checkpointing by creating insert queries to restore a table's state. Since these tables have the potential to store thousands or millions of records, it's infeasible to JSONify these many insert queries while checkpointing. Similarly, in the case of a file-based state, the file size can grow to a large value as the number of requests increases and it won't be feasible to read the file into a string and return it in the `checkpoint()` method.

Thankfully, Gigapaxos provides a static class called `LargeCheckpointer` to save us in such a scenario. `LargeCheckpointer` helps us by providing two static methods - `createCheckpointHandle()` and `restoreCheckpointHandle()`. To use this class, the primary requirement is to save the checkpoint state into a file instead of a variable. In the case of a DB-based state, this file can be a `.sql` file containing the insert queries. In the case of a file-based state, it can be the same file itself.

The `createCheckpointHandle()` method takes the file name as an argument and returns a JSON string, called "handle". This handle string can be conveniently returned by our own `checkpoint()` method, and it contains 3 unique keys that can only be identified by the `restoreCheckpointHandle()` method. Upon restoration, when this method is invoked within our `restore()` method, it verifies whether the string is a handle. Once verified, it restores the data from the checkpoint file into the specified file and returns its name, which we can access to restore the state. In this way, we can successfully use files and `LargeCheckpointer` to handle large states.

In this example, we have a new client and application to exhibit large checkpointing. The client `BookScannerDBAppClient` ([BookScannerDBAppClient.java](../blob/bd262328c29b7c88d72f0a6517dd7fbae13c6723/src/edu/umass/cs/gigapaxos/examples/checkpointrestore/BookScannerDBAppClient.java)) reads a `.txt` file (essentially a book) and converts it into multiple sets of 20 lines, signifying each set of 20 lines as a "page". The sample book gets converted into 428 such "pages", which gives us enough iterations to trigger the `checkpoint()` method. The client sends each page's text along with the page number, together as a JSON, in its request and expects the application to save this info into a table in the database.

In the application `BookScannerDBApp` ([BookScannerDBApp.java](../blob/bd262328c29b7c88d72f0a6517dd7fbae13c6723/src/edu/umass/cs/gigapaxos/examples/checkpointrestore/BookScannerDBApp.java)), we maintain one table for each server instance, namely `book_checkpointar0`, `book_checkpointar1` and `book_checkpointar2`. The table contains only four columns - `id`, `page_no`, `page_text` and `datetime_added`, but the `page_text` is destined to have large `text` values, which leads to a large DB state in this application. It also initializes two files - `checkpoint_<instance_name>.sql` and `restore_<instance_name>.sql` to save and restore the large state.

The `execute()` method simply receives the requests, separates `page_text` and `page_no` from the JSON received and saves it in the database table. Once we reach the threshold of [`CHECKPOINT_INTERVAL`](../../blob/bd262328c29b7c88d72f0a6517dd7fbae13c6723/src/edu/umass/cs/gigapaxos/PaxosConfig.java#L410) requests, the `checkpoint()` method gets triggered. Here is its implementation for our example:
```
    @Override
    public String checkpoint(String name) {
        Path checkpointPath = Paths.get(this.checkpointFilename);
        try {
            if (!Files.exists(checkpointPath)) {
                Files.createFile(checkpointPath);
            }
            ResultSet resultSet = connection.createStatement()
                    .executeQuery(String.format("select * from %s order by id;", tableName));
            while (resultSet.next()) {
                int id = resultSet.getInt("id");
                int pageNo = resultSet.getInt("page_no");
                String pageText = resultSet.getString("page_text");
                String timestamp = resultSet.getString("datetime_added");
                Files.writeString(checkpointPath, String.format("INSERT INTO %s (id, page_no, page_text, datetime_added) " +
                        "values (%d, %d, E'%s', '%s');", this.tableName, id, pageNo, pageText.replace("\n", "\\n"), timestamp) + System.lineSeparator(), StandardOpenOption.APPEND);
            }
        } catch (Exception e) {
            e.printStackTrace();
        }
        return LargeCheckpointer.createCheckpointHandle(this.checkpointFilename);
    }
``` 
As evident, the method first creates the empty checkpoint file and then adds all the current records in the table (ordered `asc` by `id`) in the form of insert queries into the SQL file. Also, note that `\n` is replaced by `\\n` so that it is not written as a line separator in the file. Once all the insert queries are written, this file name is fed to LargeCheckpointer's `createCheckpointHandle()` method to save the checkpoint file's info, and it returns the "handle" string, which we return as the final checkpoint state.

Next, whenever an instance's state is restored, the `restore()` method calls the `restoreCheckpointHandle()` and feeds it the "handle" string along with the restore file name:
```
    public boolean restore(String name, String state) {
        if (LargeCheckpointer.isCheckpointHandle(state)) {
            try {
                if (Files.notExists(Paths.get(this.restoreFilename))) {
                    Files.createFile(Paths.get(this.restoreFilename));
                }
                LargeCheckpointer.restoreCheckpointHandle(state, this.restoreFilename);
                List<String> insertQueries = Files.readAllLines(Paths.get(this.restoreFilename));
                connection.createStatement().executeUpdate(String.format("TRUNCATE %s;", this.tableName));
                for (String insertQuery : insertQueries) {
                    connection.createStatement().executeUpdate(insertQuery);
                }
            } catch (Exception e) {
                e.printStackTrace();
            }
        }
        return true;
    }

```
Note that it is essential to create the restore file first since the checkpoint state data has to be copied into this file. Once `LargeCheckpointer` does its job, we can easily read from this file, truncate the existing table and insert these records freshly to restore the table's state up to the checkpoint's moment. Gigapaxos takes care of rerunning the requests from checkpoint up to the latest one. Also, note that we use the `LargeCheckpointer.isCheckpointHandle()` method to verify that the `state` string is a handle, otherwise, it means that this is a fresh instance with no saved state where we do not need to do anything.

Please follow the steps below to successfully run this example code:
1. Make sure to stop all servers and clear the existing state using the stop all and clear all commands.
2. Comment lines #1-5 and uncomment line #5 in `checkpoint.properties` to enable `BookScannerDBApp` as the server application. Start the servers using the `start all` command
3. Once the servers are up, run the client using the command below:
```
bin/gpClient.sh -DgigapaxosConfig=conf/examples/checkpointrestore.properties edu.umass.cs.gigapaxos.examples.checkpointrestore.BookScannerDBAppClient
```
4. Once the client runs successfully, verify the data in tables. Use the query `select count(*) from book_checkpoint<ar0|ar1|ar2>;` for each table to verify number of records in each table (should be 428). Run the query `select * from book_checkpoint<ar0|ar1|ar2> order by id desc limit 2;` to verify the last two pages are the same in all three tables.
5. Restart the instance `CheckpointAR2` and notice that a file called `restore_CheckpointAR2.sql` emerges in the directory `helperfiles/current_state`. Open the file, it should contain insert queries for the first 400 records of the table `book_checkpointar2`.
6. Repeat Step #4 to verify that CheckpointAR2 is in the same state as the other two. In this way, we can observe how large states can be handled using `LargeCheckpointer.java` interface.
7. You can also restart all the servers to restore all three of them using the saved checkpoint. In this case, you will find three files namely `restore_CheckpointAR0.sql`, `restore_CheckpointAR1.sql` and `restore_CheckpointAR2.sql`, each containing 400 insert queries.  