## Problem Statement
Currently, agents can't be easily authenticated. To authenticate an agent, a user has to login to their profile page and add a new agent. They are given the option to give it a friendly name, and then a random id and secret are generated for them. They then have to take this id and secret over to the agent and put it in the environment variables. They can currently reuse this id and secret across all of their agents if they would like, however then tracking individual agents for metrics purposes becomes more difficult. So they could repeat the process over and over again for each agent, but whether they are deploying 5 agents or they are deploying 50 agents, this process does not scale very well.

## Prior Art

## Option 1 - Agent enrollment tokens
User is given an "Agent Enrollment Token" (AET). This token is unique to that user. When deploying agents, the user can provide the AET to the agent as part of the config (likely via an environment variable). This AET can be given to every agent. Then, when the agent starts up for the first time and points to the server, it says "Hey here's my AET! Can I have an identity please?" and the server does a lookup of the AET. If it matches a known AET, the server will generate a unique identifier for the agent, as well as a unique agent secret, which will be passed back in the response. This AET is _only_ used for agent registration and does not authorize the agent to any other API endpoints, be it user-facing APIs or agent-facing APIs.

The agent will then take this identifier and secret and save it to it's own configuration and future requests to the server will provide the identifier and secret to authenticate. The identifier is considered to be "public" information, in that it is included in the scan results that every agent submits. The secret is what is doing the heavy lifting of the authentication, however the secret and identifier must match an agent record in the database for a request to be valid.

From now on, the agent MUST use the ID and secret that it got upon enrollment, and SHOULD NOT present the enrollment token again. If it presents the AET again, it will be registered as a new agent, leaving the old identifier as abandoned.

This scheme enables agent authentication to be more easily deployed because all agents can be deployed with the same initial secret and then new secrets will be loaded after enrollment. The only question/concern is with regards to how this plays with docker. It may need to store it's authentication information in a persistent file so that the container can be restarted without losing it and creating orphan agents in the database.

If agent authentication is not enabled and agents are deployed without an AET, the startup process will still assign the agent a unique identifier and secret, which it will save and use for future requests. The only difference is that on the server side, these agents are "unclaimed" which means that they don't belong to any user. If agent authentication is later turned on, these agents will be authenticated and continue to work. A user may claim an agent by providing their AET to the agent and restarting. On the next boot, it will see that an AET is present and will send the server an authenticated request (using it's existing ID and Secret) to say "By the way, I have this AET now, please update your database accordingly." This allows agents to be claimed by a user without them becoming a "new" agent.

Pros:
* Deployment agnostic. Can run on kubernetes, docker swarm, just straight terraform deployments, manual deployments, etc.

Cons:
* Writing/maintaining our own security code.

## Option 2 - Cloud-native Kubernetes Pod authentication
Kubernetes provides each Pod (a container) with a unique identity token that authenticates itself to the Kubernetes API controller. These tokens can be used as an identity token for other services. Kubernetes can then be used to attest to that pod's identity

Pros:
* Cloud native, does not require any custom identity management systems
* Scaling up is entirely transparent and can be handled by a k8s cluster

Cons:
* Restricts deployment, or at least agent authentication, to k8s