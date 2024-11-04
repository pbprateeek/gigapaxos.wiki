Here, we learn how to use Gigapaxos if you have a windows machine. We will take the StatefulAdderApp ([StatefulAdderApp.java](https://github.com/MobilityFirst/gigapaxos/blob/master/src/edu/umass/cs/gigapaxos/examples/adder/StatefulAdderApp.java)) as an example to understand how to use the gpServer.cmd and gpClient.cmd scripts.

## Running servers on your local Windows machine

Running Gigapaxos locally on a Windows machine is the same as Linux, apart from a few changes in the command. In order to start the StatefulAdderApp ([StatefulAdderApp.java](../blob/3b055bbb219be254fc093a0073588c881a443dd1/src/edu/umass/cs/gigapaxos/examples/adder/StatefulAdderApp.java)), open Command Prompt, navigate to the `gigapaxos` directory and run the following command:
```
.\bin\gpServer.cmd "-DgigapaxosConfig=conf\examples\adder.properties" start all
``` 
As can be seen, the important difference is that unlike Linux, the optional argument `-DgigapaxosConfig=conf\examples\adder.properties` has to be enclosed in quotes. The other commands are also similar in format:
```
.\bin\gpServer.cmd "-DgigapaxosConfig=conf\examples\adder.properties" stop all
.\bin\gpServer.cmd "-DgigapaxosConfig=conf\examples\adder.properties" clear all        #To stop and clear the state
.\bin\gpServer.cmd "-DgigapaxosConfig=conf\examples\adder.properties" restart all
.\bin\gpServer.cmd "-DgigapaxosConfig=conf\examples\adder.properties" start AdderAR0   #Start or stop one particular server
.\bin\gpServer.cmd "-DgigapaxosConfig=conf\examples\adder.properties" stop AdderAR0

#If using default gigapaxos.properties file
.\bin\gpServer.cmd start all
.\bin\gpServer.cmd stop all
.\bin\gpServer.cmd clear all
``` 

Similarly, to run the StatefulAdderAppClient ([StatefulAdderAppClient.java](../blob/3b055bbb219be254fc093a0073588c881a443dd1/src/edu/umass/cs/gigapaxos/examples/adder/StatefulAdderAppClient.java)), run the following command in another Command Prompt window/tab with `gigapaxos` as the base directory:
```
.\bin\gpClient.cmd "-DgigapaxosConfig=conf\examples\adder.properties" edu.umass.cs.gigapaxos.examples.adder.StatefulAdderAppClient
```

Make sure to execute `ant jar` before proceeding with running the client and server.