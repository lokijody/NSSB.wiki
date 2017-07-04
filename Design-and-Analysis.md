# Design and Build

### First, lets all agree that there is truly no such thing as a completely secure network! 
We can only add more security to a lesser secure network. By adding and applying security it will always impact availability , confidentiality, and integrity. (oh, that CIA triangle again). By applying more security we are trying to minimize the probability of an attack or compromise. The smaller the target, the harder it is to hit.
***
There are several phases in building a network, let alone the fact you are trying to build a **Defense in Depth** Network.
* 1) Planning
* 2) Choosing what fits your **needs**
* 3) Initial layout and trouble shooting your network
* 4) To DMZ or Not to DMZ
* 5) Why can't I get to my {**__insert service here__**}? (Internet withdrawals)
* 6) Oh that Murphy's Law
## Planning
Our first topic will be about planning your network defense. every solid and reliable network was first conceptualized with a minimal design or Map. We must ask ourselves a few questions in this phase of our construction. following the **Who,what,where,when,why,and How** lets attempt to ask our questions about this design. We certainly don't want over design the network, that would add latency and slow our network. We don't want to under design it, that allows for possible compromise of our network.

* Who is using this network?
* What are we attempting to protect?
* Where are we deploying this?
* When does this need to be fully operational (Time line)
* Why is obvious.. to provide **more** security
* How?
    * Will it be a Physical deployment or a virtual deployment?

### Concept

A typical defense in depth network would have a Router or Firewall at the "Head" of the network, followed by a firewall behind it, and then your clients. You might consider adding another router after your rear firewall, but keep in mind the this may impact performance on your network.