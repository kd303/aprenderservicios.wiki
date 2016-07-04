References
- [12 factor application](http://12factor.net/)

Following are some of the principals I want to try:

 1. **Backing Service as attached resources**
*"The code for a twelve-factor app makes no distinction between local and third party services. To the app, both are attached resources, accessed via a URL or other locator/credentials stored in the config. A deploy of the twelve-factor app should be able to swap out a local MySQL database with one managed by a third party (such as Amazon RDS) without any changes to the app’s code."*

 2. **Disposability**
*Processes should strive to minimize startup time. Ideally, a process takes a few seconds from the time the launch command is executed until the process is up and ready to receive requests or jobs. Short startup time provides more agility for the release process and scaling up; and it aids robustness, because the process manager can more easily move processes to new physical machines when warranted.
Processes shut down gracefully when they receive a SIGTERM signal from the process manager. For a web process, graceful shutdown is achieved by ceasing to listen on the service port (thereby refusing any new requests),* **allowing any current requests to finish, and then exiting**.*Implicit in this model is that HTTP requests are short (no more than a few seconds), or in the case of long polling,* **the client should seamlessly attempt to reconnect when the connection is lost.**

3. **Concurrency**
*An individual VM can only grow so large (vertical scale), so the application must also be able to span multiple processes running on multiple physical machines.
The process model truly shines when it comes time to scale out. The share-nothing, horizontally partitionable nature of twelve-factor app processes means that adding more concurrency is a simple and reliable operation. The array of process types and number of processes of each type is known as the process formation*
*Twelve-factor app processes should never daemonize or write PID files. Instead, rely on the operating system’s process manager* **(such as Upstart, a distributed process manager on a cloud platform, or a tool like Foreman in development)** *to manage output streams, respond to crashed processes, and handle user-initiated restarts and shutdowns.*