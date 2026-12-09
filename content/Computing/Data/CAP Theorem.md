---
aliases:
  - Consistency
  - Availability
  - Partition Tolerance
tags:
  - computing
  - data
sources:
  - https://www.ibm.com/think/topics/cap-theorem,
  - https://en.wikipedia.org/wiki/CAP_theorem
---
CAP theorem describes the tradeoff between Consistency, Availability and Partition Tolerance of data. It is a foundational principle to consider during [[Software System Design]]. Most large-scale software systems that serve millions of users are systems that are distributed across the world, and are known as distributed systems. [[#Partition Tolerance]] is a given for distributed systems, so often the tradeoff becomes between [[#Consistency]] and [[#Availability]]. 

# Consistency
Consistency means that all clients connected to the [[system]] can see the data at the same time, no matter which node in the system they are connected to. For this to happen, if a client writes to the database then it needs to instantly be forwarded or replicated across all other nodes in the system for it to be considered successful. Consistency is important when every [[Database|database]] write requires a subsequent database read. Systems that depend on this mode of operation with their data must ensure data consistency across their systems. 

# Availability
Availability means that any client making a request for data gets a response, even if one or more nodes are down. High availability is crucial for applications that need to provide uninterrupted service, such as a social media application or a multiplayer game. 

# Partition Tolerance
A partition is a communications break within a distributed system, for example a lost or temporarily delayed connection between two nodes. Partition tolerance is therefore means that the cluster of databases will continue to work in spite of communication breakdowns between nodes in a system. Partition tolerance is **almost always non-negotiable in the context of a large-scale software** application that has users across the world. This is because these systems are distributed, and the partitioning of data has to happen to account for latency. 

---
# Types of Databases
## CP Database
a CP database delivers [[CAP Theorem|Consistency]] and [[CAP Theorem|Partition Tolerance]] at the expense of availability. When partitions occur between any two nodes, the system has to shut down the non-consistent node until the partition is resolved. 

## AP Database
An AP database delivers [[CAP Theorem|Availability]] and [[CAP Theorem|Partition Tolerance]] at the expense of consistency. When a partition occurs, all nodes remain available. However those at the wrong end of a partition might return an older version of data than others. Then, when the partition is resolved, the AP databases will re-synchronise all of the nodes to repair all inconsistencies in the system. 

## CA Database
A CA database delivers [[CAP Theorem|Consistency]] and [[CAP Theorem|Availability]] across all nodes. However, it cannot do this if there is a partition between any two nodes in the system and therefore cannot deliver fault tolerance. The CA database is theoretical for distributed systems. In a distributed system, partitions cannot be avoided and therefore a CA database cannot exist in this context. 

---

More on CAP: [here](https://www.ibm.com/think/topics/cap-theorem) and [here](https://en.wikipedia.org/wiki/CAP_theorem). 