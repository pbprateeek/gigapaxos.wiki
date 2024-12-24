Running an application on Gigapaxos enables us to make it fault tolerant. In all of the previous tutorials, we had a dedicated java-based client through which we send requests to the active server replicas (ARs). This client, on its end, is intelligent enough to decide which server should receive a request and then our paxos mechanism ensures that this request is updated in all replicas' state.

However, most of the web applications, which require fault tolerance, consist of a web-based UI client (often written in javascript or javascript-based frameworks). Such a client usually interacts with a user on a web browser and communicates with the backend application using HTTP APIs. To facilitate such a frontend client, we provide a combination of two utilities which helps a developer make their web application completely fault tolerant, backed by Gigapaxos.


## Using XDN
Repository Link: [https://github.com/fadhilkurnia/xdn](https://github.com/fadhilkurnia/xdn)

XDN is a framework which deploys an application in a fault tolerant manner, meaning there will be multiple Replicated State Machine (RSM) instances of the application, all maintaining a consistent state using Gigapaxos. The main requirement of being able to use XDN is that the application should expose HTTP APIs which are essential for interacting with the frontend. Many frameworks like Springboot in Java are designed to enable an application expose RESTful HTTP APIs upon successful deployment.

In order to use XDN, a docker image is needed for the application, which enables the application to run in a dockerized container and the APIs are then accessible on the docker container's IP address + port number. Assuming the docker image is present in local, or published in Docker hub, here are the steps to use XDN:
1. Clone the repository:
```
git clone https://github.com/fadhilkurnia/xdn.git
cd xdn
```
2. Compile the project using `ant jar` or running the following script:
```
./bin/build_xdn_jar.sh
```
3. Compile the `xdn` CLI tool and ensure it is a part of the `PATH` variable:
```
./bin/build_xdn_cli.sh
export PATH=/path/to/project/xdn/bin/:$PATH
```
4. Open two tabs/windows of Terminal side-by-side and run the following command in the left tab/window:
```
./bin/gpServer.sh -DgigapaxosConfig=conf/gigapaxos.local.properties start all
```
In the right tab/window, run the following commands:
```
export XDN_CONTROL_PLANE=localhost
xdn launch <service_name> --image=<docker_image_local_or_hub> --state=/app/data/ --deterministic=true
```
Since we are using `gigapaxos.local.properties`, the first command deploys ARs on ports 2000, 2001 and 2002 in `localhost` i.e. `127.0.0.1`. One reconfigurator gets deployed on port 3000. The second command launches the `XDN` utility, which enables these three replicas to deploy separate docker containers on their own. 

The application's APIs are now accessible directly on the ARs' HTTP ports (port number + [`HTTP_PORT_OFFSET`](../blob/950514464520078da9fe4ae4f57cdb973b61814f/src/edu/umass/cs/reconfiguration/ReconfigurationConfig.java#L373)). However, in order to access them, an additional request header named `"XDN"` is needed, having the value as `service_name`. This is required because one AR can be used across multiple services (applications).
```
curl -v http://localhost:2300/api/sample_endpoint -H "XDN: service_name"
curl -v http://localhost:2301/api/sample_endpoint -H "XDN: service_name"
curl -v http://localhost:2302/api/sample_endpoint -H "XDN: service_name"
```

In this way, XDN enables an existing backend application (able to expose HTTP APIs) to become fault tolerant and have multiple replicated server instances, all synced up using Gigapaxos. The next step is enabling the frontend framework to use these replicated servers in an intelligent manner, rather than being dependent on one server instance. This is where the reconfig-async-client library comes in.

## Using reconfig-async-client library
Files: [reconfig-async-client-javascript-compatible.js](../blob/950514464520078da9fe4ae4f57cdb973b61814f/reconfig-async-client-javascript-compatible.js) and [reconfig-async-client-react-compatible.js](../blob/950514464520078da9fe4ae4f57cdb973b61814f/reconfig-async-client-react-compatible.js)

The reconfig-async-library is a handy library which can be used in any javascript-based frontend code to enable its interact with the above deployed RSMs via HTTP APIs. It is written in javascript and internally uses the `fetch` library to make HTTP API calls to the backend. There is only one method provided by this library, known as `sendRequest()`.

In order to harness the full functionality of this library, every HTTP call made from the frontend () to the backend application needs to be made now using this method. For instance, if there was a call made using the `fetch` method of javascript:
```
fetch("http://localhost:8080/api/sample_endpoint")
      .then((response) => {
           if (!response.ok) {
              window.alert("Failed to fetch data: received invalid response.");
              return [];
           }
           return response.json();
       })
      .then((json) => {
           // action upon successful response
       })
      .catch((err) => {
           window.alert("Failed to fetch data due to the following error: " + err.message);
      });
```
Usually, any function making an HTTP call to the backend is usually a standard library function, being fed the complete HTTP endpoint, request headers, request specifications (like type of request), a JSON body (in case of POST, PUT or DELETE), a function executed following a success response and a function executed following a failure or error. 

The `sendRequest()` also require the same argument s
