Istio A/B Testing Mission
Group: Testing
Owner: Lincoln Baxter, III
Description
This mission showcases the usage of Istio routing to create A/B testing functionality (alternatively blue/green deployments for production releases).

We will demonstrate an A/B route, where a consumer is given access to either Service A or Service B depending on runtime conditions dictated by the Istio routing rules, and controlled by a web front-end (which could simulate an administrative operations user-interface, or automated deployment controller.)

Example:  https://github.com/redhat-developer-demos/istio-tutorial#smart-routing-based-on-user-agent-header-canary-deployment 

Doc : Christian's blog comparing a/b and blue/green
User Problem
In a microservice topology (MST), the problem of managing upgrades and rollouts of new functionality, or optimizing and incrementally testing alternate implementations becomes increasingly complex due to the increased complexity of the system as a whole. E.g. The more services participate in a microservices architecture, the most likely it will be that services will need to be independently upgraded and patched - this results in parts of the microservice architecture being unavailable unless traffic can be routed to alternate endpoints dynamically. The operations processes required to take down the entire system are not practical for systems beyond a simple design.

During upgrades/rollouts of any given individual service in an MST, the goal of an A/B deployment (or A/B test) is to deploy two versions (A and B) of a service in parallel, then divert traffic either incrementally or via a cutover to the new version of the service once it becomes fully available. The older version remains running in case of deployment failure, and traffic can be restored to its original pattern if errors are detected.

There are several benefits to this integration/deployment pattern. This prevents outage windows, and makes avoiding “the all night deployment” possible because updates can more reliably occur during normal working hours without disrupting system function. Due to the ease with which traffic can be re-routed, A/B routing also helps limit the duration of outages due to system failure that would traditionally only be restored by rolling back the newly deployed service to the prior version entirely.
Concepts and Architectural Patterns
Istio
A/B deployments
Application routing
Runtime configuration changes
Hot deployment
Version control
Prerequisites
User has installed the booster onto an OpenShift 3.9+ instance with Istio 0.6+
Web application to act as client UI. (Displays service responses in a text log.)
Two different back-end service versions (deployments A and B) are up and running. Service A responds in ~300ms. Service B always responds in ~100ms. Message responses identify the recipient.
Istio rules are defined to split the traffic according to a set percentage.
Use Case
User opens “Istio A/B Testing” demo application landing page.

User is presented with three buttons at the top of the page.
Each button is labeled:
“0% to Service B.”
“50% to Service B.”
“100% to Service B.”


The application displays the active button as disabled and styled green, and the inactive buttons are enabled and styled default to make it clear which option is selected.

User is presented with a scrollable, text-based message log at the bottom of the page that displays responses received from services.

Application begins sending traffic/receiving to/from service endpoint as exposed via Istio route, which is currently directed to service A.
Application sends a message every 500ms, displaying responses when they are received.
Application logs each service response in the text log: Ex.: “Response received from service A in 300ms”.

User clicks one of the alternate buttons, and the Istio traffic route rule is updated with percentages that reflect the state of the web application.
User clicks toggle to divert 100% of traffic from Service A to Service B.
User waits to see responses come from services displayed in log.
User clicks toggle to divert 50% of traffic from Service A to Service B.
User waits to see responses come from services displayed in log.


Application displays responses received from either or both services as they are received:
“Response received from Service A in 300ms.”
“Response received from Service B in 100ms.”


User reads log and confirms that responses have started to (or completely) transitioned from Service A to Service B.


User may then reverse the action and restore traffic flow from Service B to Service A. (Reverse step 5, then proceed to repeat steps 6 and 7.)


Questions
Can Istio configuration be updated at runtime?
Can we dynamically update Istio configuration from the application/Pod space/environment (e.g. from within the application itself)?

