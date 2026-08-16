<img src="https://cdn.prod.website-files.com/677c400686e724409a5a7409/6790ad949cf622dc8dcd9fe4_nextwork-logo-leather.svg" alt="NextWork" width="300" />

# Break a Distributed System on Purpose

**Project Link:** [View Project](https://nextwork.ai/projects/56330f0f-e0c6-474e-bda9-d625ff412ba0)

**Author:** Anil kumar  
**Email:** anilkumar9875181@gmail.com

---

![Image](https://nextwork.ai/lighthearted_brown_festive_penguin/uploads/56330f0f-e0c6-474e-bda9-d625ff412ba0_ris7uz4u)

## Project Overview: Exploring the CAP Theorem

### Goals and motivation

In this project, I'm building 3-node distributed cluster so that I can working of distributed systems

## Building the Distributed Node and Cluster

### Setting up the project

In this step, I'm setting up flask application so that I can store key-value

![Image](https://nextwork.ai/lighthearted_brown_festive_penguin/uploads/56330f0f-e0c6-474e-bda9-d625ff412ba0_4yjkejh9)

### Project files and their roles

I created 4 files. They are
1. app.py--contains all API logic using flask
2.requirements.txt--contains packages used in building API
3.Dockerfile--builds docker image with app.py
4.docker-compose.yml--helps in creating multiple nodes of same image and connect them with a private network

## Launching the Cluster and Verifying Replication

### Normal operation goals

In this step, I'm launching 3-node cluster so that I can confirm all nodes are reachable

![Image](https://nextwork.ai/lighthearted_brown_festive_penguin/uploads/56330f0f-e0c6-474e-bda9-d625ff412ba0_9897rzta)

### Consistency before any partition

In CP mode, writes to node1 are replicated to all other nodes as well The CAP theorem doesn't force a trade-off yet because all nodes are working condition

## Simulating a Network Partition in CP Mode

### Partition simulation approach

In this step, I'm simulating a partition so that I can observe CP mode rejecting a write to project consistency

![Image](https://nextwork.ai/lighthearted_brown_festive_penguin/uploads/56330f0f-e0c6-474e-bda9-d625ff412ba0_tl0ju0r5)

### Why CP mode rejects writes

Node1 rejected the write because in CP mode the consistency of data over all systems is compulsory

## Observing Split-Brain in AP Mode

### Switching to AP mode

In this step, I'm switching to AP mode so that I can observe writing of data even after partition and data is not replicated

### CP vs AP trade-offs explained

In CP mode the system are data-accurate and synchronized while in AP mode the system are constant-uptime and operational responsive

## Implementing Conflict Resolution with Last-Write-Wins

![Image](https://nextwork.ai/lighthearted_brown_festive_penguin/uploads/56330f0f-e0c6-474e-bda9-d625ff412ba0_pfapdzbj)

### Trade-offs of eventual consistency

In this project extension, I observed that last-write-wins resolves conflicts by comparing the timestamps and using the latest data

## Reflections and Key Takeaways

### Tools and concepts mastered

The key tools I used include Flask,Docker Key concepts I learnt include management of distributed systems and CAP theorem

### Time and challenges

This project took me approximately 1-1.5 hrs The most challenging part was secret mission i.e.., to add sync with timestamp on my own

### Looking ahead

I did this project today to learn how to manage distributed systems Another skill I want to learn is ntg

---

*Built with [NextWork](https://nextwork.ai) - [View this project](https://nextwork.ai/projects/56330f0f-e0c6-474e-bda9-d625ff412ba0)*
