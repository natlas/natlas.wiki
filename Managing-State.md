## Server

State in the natlas server is handled in two ways. State such as logged in users, scope, user accounts, agent configuration, and rescan requests are all stored in a persistent database (default sqlite3). 

State of the cyclic prng is kept entirely in memory and we've not yet figured out a good way to handle this. That's why, when rebooting natlas, the cycle restarts with a different cycle. This is also the main pain point for moving to a model where there could be multiple natlas servers processing scan results and handling user browsing activity (via a load balancer). Each server would have it's own PRNG and cycles would overlap in weird ways, making it harder to guarantee cycle coverage.

The server does not currently keep track of scope targets that have been distributed to agents for scanning, which means it cannot reschedule the target if the agent goes offline and doesn't deliver results for that target. This could be adjusted to automatically hand out jobs that didn't have any response come back by monitoring the platform configured "scan time" and adding a reasonable buffer on top of that value to support transit time plus potential network interruptions.

## Agents

Agents don't currently, to the best of my knowledge, maintain any state outside of the configuration options that are loaded into memory from the environment (or the .env file) at runtime. Eventually I'd like to change this to have agents maintaining some state information about the general health and statistics of the agent, which can be transmitted back to the server for health monitoring.