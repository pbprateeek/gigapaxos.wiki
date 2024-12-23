Running an application on Gigapaxos enables us to make it fault tolerant. In all of the previous tutorials, we had a dedicated java-based client through which we send requests to the active server replicas (ARs). This client, on its end, is intelligent enough to decide which server should receive a request and then our paxos mechanism ensures that this request is updated in replicas' state.

However, most of the web applications, which require fault tolerance, consist of a web-based UI client (often written in javascript or frameworks based on javascript). Such client usually interacts with a user on a web browser and communicates with the backend application using HTTP APIs. To facilitate such a frontend client, we provide a combination of two utilities which help you completely make your web application fault tolerant, backed by Gigapaxos.


## Using XDN





e have built a javascript library to enable your  