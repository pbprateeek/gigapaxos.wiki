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

The reconfig-async-library is a handy library which can be used in any javascript-based frontend code to enable its interaction with the above deployed RSMs via HTTP APIs. It is written in javascript and internally uses the `fetch` library to make HTTP API calls to the backend. There is only one method provided by this library, known as `sendRequest()`.

In order to harness the full functionality of this library, every HTTP call made from the frontend to the backend application needs to be made now using this method. For instance, if there was a call made using the `fetch` method of javascript:
```
fetch("http://localhost:8080/api/sample_endpoint", {
            method: "POST",
            body: JSON.stringify({key1: "value1", key2:"value2"}),
            headers: {"Content-type": "application/json; charset=UTF-8"}
      })
      .then((response) => {
           if (!response.ok) {
              window.alert("Failed to fetch data: received invalid response.");
              return [];
           }
           return response.json();
       })
      .then((json) => {
           // action upon successful response
       });
```
Usually, any function making an HTTP call to the backend is usually a standard library function, being fed the complete HTTP endpoint, request headers, request specifications (like type of request), a JSON body (in case of POST, PUT or DELETE), a function executed following a success response and a function executed following a failure or error. 

The `sendRequest()` method requires similar arguments - endpoint, request (including specifications like GET, POST etc., headers and body), function for successful response and function for error response. However, instead of providing the URL, it just requires the endpoint. The `sendRequest()` method is capable of deciding which replica server should be called at that instant and thus it only requires the endpoint. However, for the same reason it also needs the reconfigurator's address (IP address + port number). The reconfigurator contains an API to enlist active replicas for the given `service_name`. Therefore, the syntax of an equivalent `sendRequest()` invocation for the above `fetch` call is as follows:
```
sendRequest("service_name", "api/sample_endpoint", {
    method: "POST",
    body: JSON.stringify({key1: "value1", key2:"value2"}),
    headers: {"Content-type": "application/json; charset=UTF-8"}
}, (json) => {
    // action upon successful response
}, () => {
    window.alert("Failed to fetch data: received invalid response.");
    return [];
}, ["127.0.0.1:3300"]);
```

As it can be seen, the `reconfig-async-client` identifies any application using its `service_name` instead of its HTTP URL. The request specifications are the same as before and the library takes care of injecting the "XDN" header (due to which it needs the `service_name`). It requires two callback functions - callback upon success and callback upon error, which should be the same as before. Replace all instances of HTTP API calls in the frontend code for the library to effectively function. 

## Example 1 - OSRM (Open Source Routing Machine)
Repository Link (Backend): [https://github.com/Project-OSRM/osrm-backend](https://github.com/Project-OSRM/osrm-backend)

Repository Link (Frontend): [https://github.com/Project-OSRM/osrm-frontend](https://github.com/Project-OSRM/osrm-frontend)

In this example, we will use the project "Open Source Routing Machine" and make it fault tolerant end-to-end, using XDN and the `reconfig-async-client` library. This application provides a user interface similar to google maps but with limited functionality. When a user pin-points two locations on the map, it gives a complete path with driving directions between the two locations.

<img align="center" width="720" alt="image" src="https://github.com/user-attachments/assets/057a856b-274f-4660-bbea-bf0be24028de" />
 
### Step 1
As OSRM provides its backend component's docker image in Docker hub, we can simply use it to deploy the backend application on XDN. However, OSRM requires a few extra steps for its deployment (as given in its documentation). We first need to download a map and store it in a convenient location and do some preprocessing on it
```
mkdir map_info                                                         // directory for storing map data
cd map_info
wget http://download.geofabrik.de/europe/germany/berlin-latest.osm.pbf //download Berlin's map
docker run -t -v "/path/to/map_info:/map_data" ghcr.io/project-osrm/osrm-backend osrm-partition /data/berlin-latest.osrm || echo "osrm-partition failed"
docker run -t -v "/path/to/map_info:/map_data" ghcr.io/project-osrm/osrm-backend osrm-customize /data/berlin-latest.osrm || echo "osrm-customize failed"
```
The last two commands partition the map data so that it can be used by the application.

### Step 2
The docker command given in the OSRM documentation to run the application is as follows:
```
docker run -t -i -p 5000:5000 -v "/path/to/map_info/:/map_data" ghcr.io/project-osrm/osrm-backend osrm-routed --algorithm mld /data/berlin-latest.osrm
```
We can see that this docker command deploys the application on port 5000 and also mounts the directory `map_info` to directory `/map_data` inside the docker container. It also requires running an additional command `osrm-routed --algorithm mld /data/berlin-latest.osrm` (known as entrypoint).
XDN provides flexibility to incorporate these additional arguments during launch, so that we can deploy OSRM backend with the same behavior in XDN as well. We can add parameters `--port`, `--entrypoint`, `--addMountSrc` and `--addMountTgt` to our existing XDN launch command to facilitate OSRM backend's deployment: 
```
xdn launch osrm_backend --image=ghcr.io/project-osrm/osrm-backend --state=/data/ --deterministic=true --port=5000 --entrypoint="osrm-routed --algorithm mld /map_data/berlin-latest.osrm" --addMountSrc="/path/to/map_info" --addMountTgt="/map_data/"
```
(Make sure you run all the commands mentioned prior to `xdn launch` in section "Using XDN", before running the above command)

### Step 3
To test whether the application's HTTP API is running on all the three replicas, run the following CURL commands:
```
curl "http://127.0.0.1:2300/route/v1/driving/13.388860,52.517037;13.385983,52.496891?steps=true" -H "XDN: osrm_backend"
curl "http://127.0.0.1:2301/route/v1/driving/13.388860,52.517037;13.385983,52.496891?steps=true" -H "XDN: osrm_backend"
curl "http://127.0.0.1:2302/route/v1/driving/13.388860,52.517037;13.385983,52.496891?steps=true" -H "XDN: osrm_backend"
``` 

### Step 4
Now it's time to run the frontend application. Run the following commands to get the frontend application up and running:
```
git clone https://github.com/Project-OSRM/osrm-frontend.git
npm install
npm start
```
Navigate to 127.0.0.1:9966 and you will be able to see a similar screen as shown in the screenshot. Currently, the application is using the remote server `https://router.project-osrm.org/route/v1`, which can be found in the file `src/leaflet_options.js`, Line 57 ([link](https://github.com/Project-OSRM/osrm-frontend/blob/0e6b825c10412e0993e455b4e7cd2e27fc50cd78/src/leaflet_options.js#L57C12-L57C52)). Our goal is to remove the application's dependency on this remote server and use our local replicated servers.

### Step 5
In any frontend application, the objective is to replace all instances of HTTP calls with `sendRequest()` method calls. Each project's code is different (and sometimes tricky) and every task involving finding such instances is unique on its own. For this code, the API calls are not directly made, but rather OSRM has its own library called `Routing.OSRMv1` (github link: [https://github.com/perliedman/leaflet-routing-machine/blob/master/src/osrm-v1.js](https://github.com/perliedman/leaflet-routing-machine/blob/master/src/osrm-v1.js)). This library object is initialized in `src/index.js`, line 150 ([link](https://github.com/Project-OSRM/osrm-frontend/blob/0e6b825c10412e0993e455b4e7cd2e27fc50cd78/src/index.js#L150)) and fed many parameters, including the `serviceURL` on line 144. Upon looking closely at the `osrm-v1.js` file, it can be observed that it has several methods. The keyword `serviceURL ` is being used in the `buildRouteUrl` method, which in turn is being invoked in the `route` method. The `route` method is responsible for making API calls, as it uses the `corslite` library for performing API operations (github link: [https://github.com/mapbox/corslite/blob/master/corslite.js](https://github.com/mapbox/corslite/blob/master/corslite.js))

We can override the `route()` method within `src/index.js`, replacing the usage of `corslite` library with our `sendRequest()` method from `reconfig-client-async`. Since the frontend code is written fully in javascript, we will use the `reconfig-async-client-javascript-compatible.js` library file which exports the `sendRequest()` method for vanilla javascript usage. 

### Step 6
Copy the file `reconfig-async-client-javascript-compatible.js` present in this project to the `src` directory in the osrm-frontend project. Import the `sendRequest` method in `src/index.js` after line 15:
```
var sendRequest = require('./reconfig-async-client');
```
Add the following code fragment after line 171 to override `router` object's `route()` method:
```
router.route = function(waypoints, callback, context, options) {
  // copy lines 57-85 from osrm-v1.js in https://github.com/perliedman/leaflet-routing-machine

  var urlObj = new URL(url);
  var endpoint = urlObj.pathname + urlObj.search + urlObj.hash;

  sendRequest("osrm_backend", endpoint, {}, (resp) => {

    // copy lines 88-105, except line 93 and 95

    callback.call(context || callback, error);
 
  }, (err) => {
    
    var error = {};
    
    // copy lines 107-119 
    
    callback.call(context || callback, error);
  }, ["127.0.0.1:3300"], this.options.timeout);

}
```
As can be seen, we separated the original code into success callback and error callback, and placed them in their respective places while calling `sendRequest()`. In the original code, lines 88-105 checked for the non-error and non-timeout case, which is the success scenario. Line 93 checks for existing error, which we have to omit for our use case, while line 95 parses response into JSON, which is already being done in the library method, hence omitted. The line `callback.call(context || callback, error)` is common in both methods because in the original code it is kept outside the if-else fragment.
In this way, we need to carefully translate the frontend code and adjust it according to the `sendRequest()` method. For this example, there was only one single instance of backend API call, but usually there are numerous such instances. 

### Step 7

Before restarting the application, replace line 48 in `src/leaftlet_options.js` with the following:
```
center: L.latLng(52.517037,13.388860),
```
This ensures that the center of the loaded map in UI is within the range of our downloaded Berlin map. Restart the frontend application by killing the existing npm process and running `npm start` again. You should be able to use the browser UI without any issues now.

Here is the consolidated set of changes needed, on github:

[https://github.com/Project-OSRM/osrm-frontend/compare/gh-pages...pbprateeek:osrm-frontend:gh-pages](https://github.com/Project-OSRM/osrm-frontend/compare/gh-pages...pbprateeek:osrm-frontend:gh-pages)

## Example 2 - Real World Demo Application
Repository Link (Backend): [https://github.com/1chz/realworld-java21-springboot3](https://github.com/1chz/realworld-java21-springboot3)

Repository Link (Frontend): [https://github.com/jiheon788/react-query-realworld](https://github.com/jiheon788/react-query-realworld)

In this example, we will use the open-source "RealWorld Demo Application" and make it fault-tolerant using XDN and `reconfig-async-client`. The RealWorld Demo application is an open-source project which provides a rudimentary Medium-like UI. Its frontend code has 61 different implementations (language and framework) and its backend code has 123 implementations (link: [https://codebase.show/projects/realworld](https://codebase.show/projects/realworld)). For this example, we are using the [React + TanStack Query + Axios](https://github.com/jiheon788/react-query-realworld) implementation for frontend and [Spring Boot 3 + Java 21](https://github.com/1chz/realworld-java21-springboot3) implementation for backend. 
<img width="720" alt="image" src="https://github.com/user-attachments/assets/69e3b119-a129-4607-8a0e-eff86ab98ba1" />

### Step 1
Since RealWorld doesn't offer any docker image, we have to build the docker image ourselves to facilitate the XDN deployment. To create a docker image, we need to create a `Dockerfile` for the application and run it. Since the documentation mentions gradle to run the application, we need to mimic the steps within our Dockerfile.
```
git clone https://github.com/1chz/realworld-java21-springboot3.git
cd realworld-java21-springboot3
```
Create the following Dockerfile while being in the current directory:
```
FROM eclipse-temurin:21-jdk AS build
WORKDIR /app
COPY . .
RUN chmod +x ./gradlew
RUN ./gradlew build --no-daemon --stacktrace
FROM eclipse-temurin:21-jdk
WORKDIR /app
COPY --from=build /app .
EXPOSE 8080
CMD ["./gradlew", ":bootstrap:bootRun", "--no-daemon"]
```
Once done, prepare the docker image by running the following command:
```
docker build -t realworld-java21-springboot3 .
```
There is a pre-built docker image available on Docker Hub as well: [`pbhindwa/realworld-java21-springboot3`](https://hub.docker.com/r/pbhindwa/realworld-java21-springboot3)

### Step 2
Running this docker image doesn't require any additional arguments, so we can simply call the `xdn launch` command without any pre-processing or extra configuration. Run all the prerequisite commands like starting the gigapaxos servers, ensuring `xdn` CLI tool is present in `PATH` etc. Finally, run the `xdn launch` command as follows:
```
xdn launch realworld_java21_springboot3 --image=pbhindwa/realworld-java21-springboot3 --state=/app/data --deterministic=true --port=8080
``` 
In case you're using the docker hub image, replace `realworld_java21_springboot3` with `pbhindwa/realworld_java21_springboot3`. 

### Step 3
Clone the frontend code and compile it using `npm`:
```
git clone https://github.com/jiheon788/react-query-realworld
cd react-query-realworld
npm install
```

### Step 4
The key here is to search for API calls within the frontend code. The API calls can be traced down by looking at button actions. For example, the Register button calls the method `onRegister()` upon submitting, and it can be found `SignUpPage.tsx`, line 21 ([link](https://github.com/jiheon788/react-query-realworld/blob/eabb81ae3bd7ffc04b2df23cf1c74e4d5385280b/src/pages/SignUpPage.tsx#L21)). This function in turn calls the `postRegister()` function, which is defined in the file `usersRepository.ts`, line 17 ([link](https://github.com/jiheon788/react-query-realworld/blob/eabb81ae3bd7ffc04b2df23cf1c74e4d5385280b/src/repositories/users/usersRepository.ts#L17)) and it turns out that this function uses the object `apiClient` from the file `apiClient.ts`, line 7 ([link](https://github.com/jiheon788/react-query-realworld/blob/eabb81ae3bd7ffc04b2df23cf1c74e4d5385280b/src/repositories/apiClient.ts#L7)). This object harnesses the `axios` library which is a lightweight library for making API calls.
If you check the directory `repositories` where `usersRepository.ts` is present, it contains a total of four such files - `articlesRepository.ts`, `profileRepository.ts`, `tagsRepository.ts`, `usersRepository.ts`, each containing similar methods (utilising `apiClient`) to call APIs exposed by backend and used in the UI. The simplest way here is to replace each and every usage of `apiClient` with the `sendRequest()` method.

### Step 5
For this case, we have a common service name but multiple instances of API calls. It is a good idea to first create a wrapper function which calls `sendRequest()`, hard-coding values like service-name, reconfigutor address, callback and error functions (since the outputs are exported and used in various places, so there is no common callback function for any of these API calls). 

First copy the file `reconfig-async-client-react-compatible.js` present in this project to the `src/repositories` directory in the `react-query-realworld` project and import its `sendRequest` method into `apiClient.ts`:
```
import sendRequest from './reconfig-async-client';
```
Now add the wrapper function:
```
export const sendRequestWithParams = async (endpoint: string, reqSpecs: any) => {
  const resp = await sendRequest(
    'realworld_java21_springboot3',
    `/api${endpoint}`,
    { ...reqSpecs },
    () => {},
    () => {},
    ['127.0.0.1:3300'],
  );
  return {
    data: resp,
  };
};
```
As we can see, we only need to provide two arguments to this function - endpoint and request (headers, body, type etc.). Common arguments like service-name, callback functions and reconfigurator address are now hard-coded to avoid repetition. Finally the API response is wrapped within an outer object with a `data` key since `axios` provides the response in this format. 

### Step 6
Replace all instances of `apiClient` usage with this wrapper function `sendRequestWithParams`. Here is an example of a modified `postRegister()` function (discussed before) with the original code commented:
```
// export const postRegister = async ({ username, email, password }: postRegisterParam) => {
//   return await apiClient({
//     method: 'post',
//     url: `/users`,
//     data: {
//       user: {
//         username,
//         email,
//         password,
//       },
//     },
//   });
// };

export const postRegister = async ({ username, email, password }: postRegisterParam) => {
  return await sendRequestWithParams('/users', {
    method: 'POST',
    body: JSON.stringify({
      user: {
        username,
        email,
        password,
      },
    }),
    headers: {
      'Content-type': 'application/json; charset=UTF-8',
    },
  });
};
```
The only change is how request is constructed (compliant with `fetch` which our library is using). It is also worth noting that once a user logs in or registers, the global variable `token` is updated with the JWT token returned in the API responses. This JWT token is then placed in all other API requests. In order to take care of this scenario, we can create a common method to ensure JWT token is present in these modified requests, if it exists (i.e. if user is logged in). Add this method in `apiClient.ts`:
```
export const initReqWithJwtToken = () => {
  const jwtToken: string | null = token.getToken(ACCESS_TOKEN_KEY);
  return jwtToken == null
    ? {}
    : {
        headers: {
          Authorization: `Token ${jwtToken}`,
        },
      };
};
```
Here is an example of its usage in `deleteArticle` method of `articlesRepository.ts`:
```
export const deleteArticle = async ({ slug }: deleteArticleParam) => {
  const reqSpecs = initReqWithJwtToken();
  return await sendRequestWithParams(`/articles/${slug}`, {
    ...reqSpecs,
    method: 'DELETE',
  });
};
```

In this way, we can take care of some special conditions while modifying the code. Make sure that you replace all the possible instances of `apiClient` throughout the code before restarting the application.

### Step 7

Restart the application by killing the existing process and rerunning the command `npm start`. The application should run successfully without any errors.

Here is the consolidated set of changes, on github: 

[https://github.com/jiheon788/react-query-realworld/compare/master...pbprateeek:react-query-realworld:master](https://github.com/jiheon788/react-query-realworld/compare/master...pbprateeek:react-query-realworld:master)