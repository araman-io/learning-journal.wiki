```mermaid
sequenceDiagram
    participant MainVerticle
    participant FooVerticle
    participant ServiceFacade
    participant ServiceBinder
    MainVerticle->>FooVerticle: deploy verticle
    activate FooVerticle
    FooVerticle->>ServiceFacade: invoke static create impl method
    FooVerticle->>ServiceBinder: register address
    FooVerticle->>ServiceBinder: bind service interface, service impl
    FooVerticle->>FooVerticle: startPromise.complete
    deactivate FooVerticle
```