# Ideas

- Feature, Notification: Add a small test script (separate from the main script) to test the sending of notifications.
- Feature, Mail: If the relay host variable is not empty, check the server's reachability via ping and also check the port (log only! Still attempt to send the email).
- Feature, Processing: Allow pre- and post-scripts to abort or undo an update process by providing specific return values to the script (e.g., via echo).
- Feature: Call pre- and post-scripts with variables so they can be used within the scripts (e.g., container name, image name, old image tag, new image tag, full generated docker run command, etc.).
- Feature: Allow pre-scripts to takeover the docker run command, so users are able to edit it in case something unusual needs to be added
- Feature: Optimize script calls (only container version):
  - `dcu --test-notification` (calls sub-script `dcu_test-notification.sh`)
  - `dcu --dryrun` (calls sub-script `dcu_dryrun.sh`, temporarily changes the config `[general] test_mode`, calls the main script, and then resets `[general] test_mode` to the original state)
  - `dcu --run` (calls the main script)
  - `dcu` (returns the parameter list)
  - `dcu --help` (returns the parameter list)

# To-Do

- In case of a failed update, also display the Docker run command in logs for troubleshooting purposes (INFO-Level)
- Add some Ideas to this project for pre- and post-scripts - just for inspiration