### OCI Cloud Shell Lab Steps

Cloud Shell is an ephemeral machine providing a pre-configured CLI environment.

#### Practical Checklist:
1. **Launch:** Click the `[ >_ ]` icon in the OCI Console header.
2. **Environment Audit:** Verify pre-installed tools using `oci --version` and `git --version`.
3. **CLI Execution:** Run `oci iam compartment list` to fetch compartment IDs via command line.
4. **File Management:** Use the built-in Upload/Download tool to move scripts between local machine and OCI.
5. **Persistence:** Observe that files stored in the `$HOME` directory (up to 5GB) persist between sessions.

#### Important Limitation:
* Cloud Shell session disconnects after **20 minutes of inactivity**.
* It provides a **5GB persistent storage** for your home directory.