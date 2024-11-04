Here, we learn how to use Gigapaxos if you have a windows machine. We will take the StatefulAdderApp ([StatefulAdderApp.java](https://github.com/MobilityFirst/gigapaxos/blob/master/src/edu/umass/cs/gigapaxos/examples/adder/StatefulAdderApp.java)) as an example to understand how to use the gpServer.cmd and gpClient.cmd scripts.

## (Prerequisite) Install Ant on Windows

Before proceeding with anything, make sure that your Windows machine has `ant` installed. Here are some quick steps to install `ant`:
1. Download the latest version of `ant` (zip file) from [this page](https://ant.apache.org/bindownload.cgi)
2. Extract the contents of the zipped file `apache-ant-1.10.15` directly into C drive
3. Open command prompt and set a new environment variable `ANT_HOME` with value `C:\apache-ant-1.10.15\`
```
set "ANT_HOME=C:\apache-ant-1.10.15\"
```
4. Check the contents of `JAVA_HOME` and if it is empty, set it as the path to your Java's default JDK directory:
```
set "JAVA_HOME=C:\path\to\your\JDK\directory"
```
5. Append `ANT_HOME` to your `PATH` variable. Once done, `echo` its value to ensure `ANT_HOME` is appended correctly:
```
set "PATH=%PATH%;%ANT_HOME%\bin\"
echo %PATH%
```
6. Check the version of `ant` using the following command:
```
ant -version
```
7. In case you get the error `File\Java was unexpected at this time`, this might be because of the JDK directory being present inside `Program Files`, which contains a space. To resolve this, create a copy of the JDK directory and place it in C drive (outside Program Files). Set `JAVA_HOME` with the updated path and run again. You should see the correct version now:
```
set JAVA_HOME=C:\jdk11.0.8_10
ant -version
```
8. Navigate to the `gigapaxos` directory and run the following command to build this project:
```
ant jar
```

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


## Running remote servers while orchestrating using a Windows machine

While running Gigapaxos locally on a Windows machine is straightforward, there are a few extra steps if you want to deploy servers remotely on cloud (for eg. AWS EC2 instances). For this example, we will assume we have AWS EC2 instances running for each of the 3 Active Replicas and 3 Reconfigurators. 
1. Update the IP addresses of each instance in the `adder.properties` (no need to change the port numbers). Also, add a new property called `USERNAME` containing the username which will be used to `ssh` to the remote machine (for AWS EC2 instances, the default username is `ec2-user`):
```
USERNAME=ec2-user

# format: active.<active_server_name>=host:port
active.AdderAR0=54.234.192.2:6000         #example IP addresses for each server
active.AdderAR1=44.202.47.182:6001
active.AdderAR2=54.174.44.160:6002

# format: reconfigurator.<active_server_name>=host:port
reconfigurator.AdderRC0=54.226.2.106:7000
reconfigurator.AdderRC1=54.146.196.181:7001
reconfigurator.AdderRC2=52.23.234.4:7002
```
2. In Linux, Gigapaxos uses `rsync` to transfer and sync required files for the remote server. However, `rsync` is not available for Windows, and thus we have to use the available alternative `DeltaCopy`. Download `DeltaCopy.zip` from its [download page](http://www.aboutmyip.com/AboutMyXApp/DeltaCopyDownloadInstaller.jsp)
3. Create a directory `DeltaCopy` in C: drive and extract the downloaded zip's contents into it
4. Update the variables `SSH_LOC` and `RSYNC_COMMAND` in `gpEnv.cmd`:
```
set "SSH_KEY="
set "SSH_LOC=C:\DeltaCopy\ssh.exe"
set "INSTALL_PATH_PREFIX="
set "RSYNC_COMMAND=C:\DeltaCopy\rsync.exe"
```
5. The last step before running `gpServer.cmd` is to create a keypair using which we can connect to the remote instances. For creating a keypair, you would need Powershell (Windows 10 and above) or git bash in your Windows machine. If they are not available, connect to one of the instances using AWS console and use its Linux interface to create the keypair. Run the following command to generate the keypair (press `Enter` twice to skip file location and passphrase):
```
ssh-keygen -t rsa -b 4096 -C "your_email@example.com"
```
6. This command will generate a public-private keypair stored in the following locations:
```
Private key: C:\Users\YourUsername\.ssh\id_rsa
Public key: C:\Users\YourUsername\.ssh\id_rsa.pub
```
If you had to generate the keypair in one of the remote instances, try to download the Private Key or just copy its contents into a local file (Create a new file in Notepad, paste the contents, save it and note down its location)

7. Update `SSH_KEY` in `gpEnv.cmd` with the private key's location:
```
set "SSH_KEY=C:\Users\YourUsername\.ssh\id_rsa"
```
8. Copy the content of `id_rsa.pub`, connect to each of the EC2 instances one-by-one and paste it in the `.ssh/authorized_keys` file:
```
# Connect to the AWS console for each of the 6 instances
# Use vi/nano with sudo permissions to edit .ssh/authorized_keys and paste the content of id_rsa.pub
```
9. Test the connectivity to the instances manually once for each of the instances:
```
ssh -x -o StrictHostKeyChecking=no -i 'C:\Users\YourUsername\.ssh\id_rsa' ec2-user@XX.XXX.XX.X
``` 
10. Now that we are all set to connect to these remote machines, we can run the scripts:
```
ant jar
.\bin\gpServer.cmd "-DgigapaxosConfig=conf\examples\adder.properties" start all
```
Once up, run `gpClient.cmd` in another Command Prompt window:
```
.\bin\gpClient.cmd "-DgigapaxosConfig=conf\examples\adder.properties" edu.umass.cs.gigapaxos.examples.adder.StatefulAdderAppClient
```