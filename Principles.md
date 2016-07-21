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

4. **Logging**  
**A twelve-factor app never concerns itself with routing or storage of its output stream. It should not attempt to write to or manage logfiles**.*Instead, each running process writes its event stream, unbuffered, to stdout. During local development, the developer will view this stream in the foreground of their terminal to observe the app’s behavior.
In staging or production deploys, each process’ stream will be captured by the execution environment, collated together with all other streams from the app, and routed to one or more final destinations for viewing and long-term archival. These archival destinations are not visible to or configurable by the app, and instead are completely managed by the execution environment. Open-source log routers (such as Logplex and Fluent) are available for this purpose.*

5. **Dependency**  
*Must explicitly and* **isolate** *dependency. - Isolation - OSGi class loader*

6. **Admin Processes**  
*Twelve-factor strongly favors languages which provide a REPL shell out of the box, and which make it easy to run one-off scripts. In a local deploy, developers invoke one-off admin processes by a direct shell command inside the app’s checkout directory. In a production deploy, developers can use ssh or other remote command execution mechanism provided by that deploy’s execution environment to run such a process.*
