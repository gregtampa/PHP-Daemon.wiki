1. This documentation is in-progress. I would gladly accept any help to fill it out or fix typos and grammatical errors. 
1. I strive to keep the code itself clean and very well commented. These docs are designed as a compliment to reading the code. 
1. Pull Requests of all kinds are appreciated and will be merged-in if they fit the project guidelines, which right now are very brief:
  * Convention over Configuration
  * No *forced* dependencies to 3rd party PHP code. Pecl is OK, Pear is not. Anything else must be optional for developers, implemented as a Plugin or in the `Core/Library` directory. 
  * Stability > Simplicity > Consistency > Feature Count. The only thing more important to me than Simplicity is `he stability of the library. Simplicity is non-negotiable. 

## Getting Started
* [Quick Start Guide](wiki/Q-&-A)
* [Application Startup Explained](wiki/Daemon-Startup-Order-Explained)
* [The Event Loop](wiki/Event-Loop)
* [Plugins](wiki/Creating-and-Using-Plugins)
* [Signal Handlers](wiki/Creating-Custom-Signal-Handlers)
* [Logging](wiki/Logging)
* [Callbacks](wiki/Using-Callbacks-And-Custom-Events)
* [Debugging Tools](wiki/Debug-Tools)

## Parallel Processing
* [The Task API](wiki/Task-API)
* [The Worker API](wiki/Worker-API)
* [The Worker API - How Named Workers Work](wiki/How-Workers-Work)
* [The Worker API - Debugging Workers](wiki/Debugging-workers)