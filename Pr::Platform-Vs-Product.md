## Product
Products are the technology-enabled offerings used by customers and employees. Their immediate and primary purpose is to enable users to perform activities that create value, in line with a business’s objectives. Product teams focus on serving the needs of end users in ways that generate revenue, lift productivity, or otherwise directly create value for a company. They operate like minibusinesses, responsible for go-to-market planning, user experience, and adoption in addition to technology delivery. For example, a retailer’s search product contributes business value by making it easy for customers to find items on a website or mobile app.

a product has a few key characteristics:
* It has users / customers, who are the key stakeholders in how the product should deliver value.
* It’s long-lived.
* It evolves over time in response to the needs and desires of the customers.
* It’s “owned” by a person or team.
* It only does what it needs to do. It as important to remove unused or under-used features as much as it is to evolve new features and functions.
* It has a name.

## Platform
Platforms are the back-end technology capabilities, whether provided by individual systems or by assemblies of multiple systems, that power products, as well as the enterprise more broadly. Platform teams focus on making an organization’s core systems accessible, reusable, and modern so that they better enable products. This collaborative approach sometimes calls for platform experts to join product teams temporarily. Make sure that product teams depend on platform teams but that platform teams never depend on product teams. The idea is to prevent any one product team from restricting the work of a platform team because that can interfere with what other product teams want to do. The one-way nature of dependencies between products and platforms might require product teams to postpone the release of certain features while platforms are being updated and to fast-track other features in the meantime.

A platform should:
* Reduce Developer Cognitive Load – software developers can be overloaded with system complexity, tooling, documentation, and organisational noise. The PaaP approach intends to reduce that cognitive load so that developers can focus on solving the problem and providing business value, quickly.
* Reduce Operational Burden – this includes everything from reducing utilisation of people, reducing friction and handoffs, improving observability, to capacity management, and documentation. Basically – making everyone’s jobs easier alongside maximising the technology ROI for the business.
* Optimise for Fast Flow – most, maybe all, organisations want to reduce the time it takes for an idea to begin returning value. This is true of commercial businesses, public sector, and other organisations such as charities.  This involves optimising the technology for flow (automation, CI/CD tooling etc) as well as people, processes and practices. This is why we can’t separate the People from the Platform: the PaaP approach is not solely technological.

What makes a **platform compelling**? Here are a few ideas:
* The platform is self-service for the overwhelming majority of use cases. **Self-service** is a key defining characteristic for a good platform. The platform should provide a team with self-service access. Specifically it should allow for self-service **provisioning**, self-service **configuration**, and self-service **management** and operation of the platform capabilities and assets. The platform shouldnt be aware what products are running on it. It should offer be responsible for the platform services while product teams take accountability for their products running on platforms.
* The platform is composable, containing discrete services that can be used independently.
* The platform does not force an inflexible way of working upon the delivery team. It offers sensible defaults
* The platform is quick and cheap to start using, with an easy on-ramp (e.g. Quick start guides, documentation, code samples)
* The platform has a rich internal user community for sharing
* The platform is secure and compliant by default
* The platform is up to date

## Value stream aligned teams
Team topologies books calls products teams as value stream aligned teams. They focus on a single value (or revenue) stream, because that singular laser focus on the success of their product maximises the return on investment. They are optimized for fast range of change or _flow_ However, it’s not efficient or effective for each stream-aligned team to use and maintain all the underlying technology beneath it. A platform team acts as the producers of the platform service to a range of consumers – the value-stream oriented product teams. 

Optimizing for speed is important. When backlogs gets chained; the tasks that had to wait for another team were 10-12x slower in elapsed time. So dependencies have a real significant impact. This hurts us in many ways: it hurts in pure throughput and responsiveness to customer need, and drives us towards more long-term planning to more efficiently manage dependencies. It also damages a team’s own accountability for outcomes, and for many teams I’ve observed this is a motivation-killer. Teams can find it easy to shift blame and stop seeking their own continuous improvement. It’s not much fun to be in one of the heavily overloaded teams servicing many noisy internal customers either.



## models
![image](https://user-images.githubusercontent.com/8291926/208287549-3dc846b1-5940-4fec-927c-9bfd8a1954f0.png)
![image](https://user-images.githubusercontent.com/8291926/208287570-660912cb-31bc-4de8-bcf0-cf915f040601.png)!
![image](https://user-images.githubusercontent.com/8291926/205655977-8e79f7a1-8c09-4cc5-b7fd-022d7a2d129c.png)

### Resources
* https://www.mckinsey.com/capabilities/mckinsey-digital/our-insights/products-and-platforms-is-your-technology-operating-model-ready
* https://martinfowler.com/articles/talk-about-platforms.html
