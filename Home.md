###  principles

* mobile first
* notifications-oriented display
* 1-click resolution
* integration with popular tools -> slack, teams, trello (task trackers, chatbots)
* rag dash, routes back to 1-click resolution
* simple reporters notification publishing interface
* host text/html
* extensible resolver from generic abstraction

### iterative dev plan
* mvp 1: reporter service, signal file sans UI abstraction, email interface, existing inbound gateway
* mmp 1: reporter service, signal file with UI abstraction, email interface, API Gateway, fixed resolvers
* mvp 2: resolver abstraction, supporting signal config
* mmp 2: UI subscriber implementation, subscriber infra
