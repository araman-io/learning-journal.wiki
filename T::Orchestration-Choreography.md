## Orchestration vs Choreography
![image](https://user-images.githubusercontent.com/8291926/204630138-3d6d804d-2f60-4ead-a2a8-7d8f15309633.png)
![image](https://user-images.githubusercontent.com/8291926/206222457-3287a8d2-76d1-423b-9b48-ba8763d9ea32.png)

In **Orchestration**, there's a service that acts as a controller and handles communications between individual microservices. Doing so ensures that each service performs its assigned part.

**Choreography** uses a completely different and fundamentally decentralized approach. Returning to the metaphor of the dance troupe, it can be said that the choreography of the services is not performed, but rather staged. By this we mean that staging occurs when participants perform their roles independently. No one element executes an explicit order; rather, each knows a set of actions it must perform in relation to the other elements with which it interacts.

**Limitations**
| Orchestration                                         | Choreography                                  |
|-------------------------------------------------------|-----------------------------------------------|
| latencies                                             | mindset shift is needed                       |
| limit beyond which central coordinator will not scale | managing the entire process is more difficult |
| too much dependence between microservices             | high complexity                               |
| a form of semi tight coupling                         |                                               |
|                                                       |                                               |

## References
* https://blog.sparkfabrik.com/en/orchestration-vs-choreography
* https://twitter.com/bytebytego/status/1600383451391471617

## References
