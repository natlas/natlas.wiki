The natlas public instance is used as a test bed for the latest commits, so you'll have to clone the latest version from github.

1. Clone the repository: `git clone git@github.com:natlas/natlas.git`
1. `git checkout v0.6.x`
1. CD into the agent directory: `cd natlas/natlas-agent`
1. Run the setup script: `sudo ./setup-agent.sh`
1. Set the server address: `echo 'NATLAS_SERVER_ADDRESS="https://natlas.io" >> .env`
1. Decide how many threads to use: `echo 'NATLAS_MAX_THREADS=X' >> .env` Play with the value for X to find the best number of threads for your agent.
1. Copy the provided systemd file: `sudo cp deployment/natlas-agent.service /etc/systemd/system/natlas-agent.service`
1. Reload the systemd daemon: `sudo systemctl daemon-reload`
1. Start the agent: `sudo systemctl start natlas-agent`