# Ideas

- Feature, Processing: Allow pre- and post-scripts to abort or undo an update process by providing specific return values to the script (e.g., via echo).
- Feature: Call pre- and post-scripts with variables so they can be used within the scripts (e.g., container name, image name, old image tag, new image tag, full generated docker run command, etc.).
- Feature: Allow pre-scripts to takeover the docker run command, so users are able to edit it in case something unusual needs to be added
- Feature: Optimize script calls (only container version):
  - `dcu --test-notification` (calls sub-script `dcu_test-notification.sh`)

# To-Do

- In case of a failed update, also display the Docker run command in logs for troubleshooting purposes (INFO-Level)
- Add some Ideas to this project for pre- and post-scripts - just for inspiration