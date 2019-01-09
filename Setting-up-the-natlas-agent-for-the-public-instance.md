1. `git clone git@github.com:natlas/natlas.git`
2. `cd natlas/natlas-agent`
3. `./setup-agent.sh`
4. Modify `config.py` and set `self.server = 'https://natlas.io'`
5. Adjust `self.max_threads` to a number of concurrent scans your box can handle
6. Run the agent by running `python3 natlas-agent.py`

**OPTIONAL**:

7. Setup a systemd unit for the agent by tweaking the example systemd unit https://github.com/natlas/natlas/tree/master/natlas-agent#example-systemd-unit
8. Put the `natlas-agent.service` file in `/etc/systemd/system/natlas-agent.service`
9. `systemctl start natlas-agent`