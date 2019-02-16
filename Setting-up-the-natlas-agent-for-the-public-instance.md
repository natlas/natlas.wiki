The natlas public instance is used as a test bed for the master branch, so you'll have to clone the latest version from github.

1. Clone the repository: `git clone git@github.com:natlas/natlas.git`
2. CD into the agent directory: `cd natlas/natlas-agent`
3. Run the setup script: `sudo ./setup-agent.sh`
4. Set the server address: `echo 'NATLAS_SERVER_ADDRESS="https://natlas.io" >> .env`
5. Decide how many threads to use: `echo 'NATLAS_MAX_THREADS=X' >> .env` Play with the value for X to find the best number of threads for your agent.
6. Copy the provided systemd file: `sudo cp deployment/natlas-agent.service /etc/systemd/system/natlas-agent.service`
7. Reload the systemd daemon: `sudo systemctl daemon-reload
8. Start the agent: `sudo systemctl start natlas-agent`