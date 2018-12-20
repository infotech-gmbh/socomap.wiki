This page shows the planned and upcomping features of socomap

* Self organizing capabilities 
  * Drop new and unused transmissions after short period
  * Drop not received transmissions after moderate period
  * Drop unused inboxes after long period (unregister) 
  * Keep received transmissions for moderate to get the received status 

* Security 
  * Samples for transmission with end to end encryption
  * Ability to change the api keys
  * Implement extended DoS protection mechanisms
  * Inbox certificate management with an additional certificate index
  * OAuth 2.0 Support for inboxes
  * Call out auth interface to grant inbox access by external systems

* Optimizations 
  * Introduce a long running call option (blocking) to suppress the periodic inbox polling
  * Cloud support for easy scalability (Docker Swarm, Kubernetes)
  * Monitoring interface (Prometheus) 
  * Logger support (Graylog) 

* Reuse
  * Allow other database backends
    * MariaDB(MySQL)
    * MongoDB
  * provide libraries to simplify the use of socomap

* And requested features!
