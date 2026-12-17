# AWS Basics Notes (System Design interviews)

## Table of contents

- [1. Region vs Availability Zone](#1-region-vs-availability-zone)
- [2. Docker image, container, virtual machine and Elastic Compute Cloud](#2-docker-image-container-virtual-machine-and-elastic-compute-cloud)
- [3. Elastic Container Service: task definition, task and service](#3-elastic-container-service-task-definition-task-and-service)
	- [3.1 Elastic Container Service on Elastic Compute Cloud (EC2) vs on Fargate](#31-elastic-container-service-on-elastic-compute-cloud-ec2-vs-on-fargate)
- [4. Stateless vs stateful services ⭐](#4-stateless-vs-stateful-services-)
- [5. Application Load Balancer and auto scaling ⭐](#5-application-load-balancer-and-auto-scaling-)
	- [5.1 Application Load Balancer and target group](#51-application-load-balancer-and-target-group)
	- [5.2 Health checks: who checks whom](#52-health-checks-who-checks-whom)
	- [5.3 Auto scaling and spare tasks for an Availability Zone failure](#53-auto-scaling-and-spare-tasks-for-an-availability-zone-failure)
	- [5.4 Overload: when new tasks have no room](#54-overload-when-new-tasks-have-no-room)
- [6. Lambda, and Lambda vs Elastic Container Service ⭐](#6-lambda-and-lambda-vs-elastic-container-service-)
	- [6.1 One copy's life: cold and warm starts](#61-one-copys-life-cold-and-warm-starts)
	- [6.2 Concurrency: how Lambda scales](#62-concurrency-how-lambda-scales)
	- [6.3 Three ways Lambda is called](#63-three-ways-lambda-is-called)
	- [6.4 Choosing Lambda or Elastic Container Service in a design](#64-choosing-lambda-or-elastic-container-service-in-a-design)
- [7. API Gateway, Application Load Balancer and CloudFront ⭐](#7-api-gateway-application-load-balancer-and-cloudfront-)
	- [7.1 Asynchronous request: a 2-minute job behind a 30-second API](#71-asynchronous-request-a-2-minute-job-behind-a-30-second-api)
- [8. Relational Database Service, Aurora, and the comparison with DynamoDB ⭐](#8-relational-database-service-aurora-and-the-comparison-with-dynamodb-)
	- [8.1 Multi-Availability Zone deployment vs read replicas](#81-multi-availability-zone-deployment-vs-read-replicas)
	- [8.2 Relational Database Service limits, and Aurora](#82-relational-database-service-limits-and-aurora)
	- [8.3 Relational Database Service vs DynamoDB: how to choose](#83-relational-database-service-vs-dynamodb-how-to-choose)
- [9. Messaging: Simple Notification Service, EventBridge, Kinesis, Step Functions ⭐](#9-messaging-simple-notification-service-eventbridge-kinesis-step-functions-)
	- [9.1 Simple Notification Service: one event, many receivers](#91-simple-notification-service-one-event-many-receivers)
	- [9.2 EventBridge: routing many events across many teams](#92-eventbridge-routing-many-events-across-many-teams)
	- [9.3 Kinesis: AWS's Kafka-like stream](#93-kinesis-awss-kafka-like-stream)
	- [9.4 Step Functions: a process of many steps](#94-step-functions-a-process-of-many-steps)
	- [9.5 Choosing, and the order system with all of them](#95-choosing-and-the-order-system-with-all-of-them)
	- [9.6 Publishing an event reliably: the transactional outbox](#96-publishing-an-event-reliably-the-transactional-outbox)
- [10. Network and identity: Virtual Private Cloud and Identity and Access Management ⭐](#10-network-and-identity-virtual-private-cloud-and-identity-and-access-management-)
	- [10.1 IP addresses, Virtual Private Cloud and subnets: public vs private](#101-ip-addresses-virtual-private-cloud-and-subnets-public-vs-private)
	- [10.2 Outgoing calls: network address translation gateway and Virtual Private Cloud endpoints](#102-outgoing-calls-network-address-translation-gateway-and-virtual-private-cloud-endpoints)
	- [10.3 Security groups: which resource may talk to which](#103-security-groups-which-resource-may-talk-to-which)
	- [10.4 Identity and Access Management: roles, policies and Amazon Resource Names](#104-identity-and-access-management-roles-policies-and-amazon-resource-names)
	- [10.5 How the network and identity layers fit together](#105-how-the-network-and-identity-layers-fit-together)
- [11. Search: Amazon OpenSearch Service](#11-search-amazon-opensearch-service)
- [12. Related notes](#12-related-notes)

---

**Abbreviations**
- **ALB:** Application Load Balancer
- **ARN:** Amazon Resource Name
- **AZ:** Availability Zone
- **CDC:** change data capture
- **CDN:** content delivery network
- **DLQ:** dead-letter queue
- **EC2:** Elastic Compute Cloud
- **ECS:** Elastic Container Service
- **IAM:** Identity and Access Management
- **JWT:** JSON Web Token
- **NAT:** network address translation
- **RDS:** Relational Database Service
- **RPO:** recovery point objective
- **RTO:** recovery time objective
- **S3:** Simple Storage Service
- **SaaS:** software as a service
- **SNS:** Simple Notification Service
- **SQS:** Simple Queue Service
- **VM:** virtual machine
- **VPC:** Virtual Private Cloud

---

## 1. Region vs Availability Zone

**Region:** a separate geographic area where AWS runs its data centers, such as `us-east-1` (N. Virginia) or `ap-south-1` (Mumbai). Regions are isolated from each other, and most resources live in the one region where you create them.
- Choose it by distance to users (latency), data residency laws, price, and which services it offers.
- Data does not leave a region unless you set that up, for example with Simple Storage Service (S3) cross-region replication or DynamoDB global tables.

**Availability Zone (AZ):** one or more data centers inside a region, with their own power, cooling and network. Each region has at least 3, far enough apart that one fire or power cut should not take out two, but close enough for low latency between them (single-digit ms).
```
Region ap-south-1
  ap-south-1a  -> app server, RDS primary
  ap-south-1b  -> app server, RDS standby
  ap-south-1c  -> app server
```

- **Multi-AZ** survives losing a data center. It is the default choice for production, and the low latency makes synchronous replication practical.
- **Multi-region** survives losing a whole region and serves distant users faster. It costs more, and replication is usually asynchronous, so a failover can lose the latest writes.
- **What AWS spreads for you:** S3 Standard, DynamoDB, Simple Queue Service (SQS), Simple Notification Service (SNS) and Lambda already run across several AZs. For Relational Database Service (RDS) and Elastic Container Service (ECS) you choose it: turn on Multi-AZ, and run the app's ECS tasks (running copies of the app, explained below) in different AZs.

---

## 2. Docker image, container, virtual machine and Elastic Compute Cloud

A Windows ISO holds everything needed to set up Windows on any PC. A Docker image is the same idea for one app.

**Image:** the app's code, runtime and libraries packed together. So a Java app runs on a machine that has Docker but no Java, because Java comes inside the image.

It is built from a Dockerfile, a text file with the steps:
```dockerfile
# start from an image that already has Java
FROM eclipse-temurin:21-jre
# add the built code
COPY target/order-service.jar /app.jar
# what to run when the container starts
CMD ["java", "-jar", "/app.jar"]
```
```
Dockerfile + code -> docker build -> image -> docker run -> container
```

- **Format:** Open Container Initiative (OCI), an open standard, so an image built by Docker also runs on ECS and Kubernetes.
- **Layers:** an image is a stack of layers (Linux files, then Java, then the code), and the container sees them as one disk. Unchanged layers are reused, so a new deploy usually uploads only the code layer.
- **Languages:** any that runs on Linux. Java, Python and Node.js pack the code plus the runtime. Go, C++ and Rust pack mostly the compiled program, so their images can be very small.

An image is only files. Running it starts a process with walls around it, so it cannot see the whole machine or take all its CPU and RAM.

**Container:** a process isolated from the others on the same machine. It sees only its own files and processes, and can be given a limit on CPU and RAM (plain Docker sets none by default, while on ECS the task definition sets it). It has one main process, which can start others. When the main process exits, the container stops, and this is how ECS knows a task (a running copy of the app) has died.

> [!NOTE]
> **Q:** Where is the container before the image is installed on it?
>
> **A:** Nowhere. Nothing is installed: the container is created from the image, as an object is created from a class in C++. One image gives many containers. Each one uses the image's layers as a read-only disk, plus a small writable layer of its own.

**Virtual machine (VM):** a whole virtual computer with its own OS. A container has no OS of its own to boot: it uses the kernel (the core of the OS) of the machine it runs on. So a container starts in seconds, while a VM usually takes a minute or more.

**Elastic Compute Cloud (EC2):** AWS's VM service. "Elastic" because you add or remove VMs at any time, "Compute Cloud" because you rent CPU and memory, and the two Cs give the 2. One VM is an **instance**, and its **instance type** fixes its size:
```
m7g.xlarge
m       family: m general purpose, c more CPU, r more memory, g and p with GPUs
7       generation: higher is newer
g       processor: g Graviton (AWS's own ARM chip), i Intel, a AMD
xlarge  size: large = 2 vCPU, xlarge = 4, 2xlarge = 8, each step doubles   -> 4 vCPU, 16 GB
```

The containers run inside an EC2 instance:
```
physical server in an AZ
  └── EC2 instance (VM, its own OS)
        ├── container: order-service      (task 1)
        ├── container: order-service      (task 2)
        └── container: inventory-worker   (task 3)
```

The VM separates you from other AWS customers, and the containers separate your apps from each other. With **Fargate** you do not see the EC2 layer: you hand over the task, and AWS provides the machine.

> [!NOTE]
> **Q:** Are containers also made and run by Docker?
>
> **A:** On a laptop, yes: Docker builds the image and runs the container. On AWS, ECS gives the order, and a container program on the machine pulls the image and starts the container: Docker on EC2 instances, and a similar program called containerd on Fargate. Both can run an image built by Docker because it uses the OCI format.

---

## 3. Elastic Container Service: task definition, task and service

At Amazon, a service runs on a fleet of hosts, and each host runs a copy of the app. ECS runs the same kind of fleet, but each copy is a container, so several copies can share one machine.

Each term exists because the one before it leaves a gap:
```
the image is on my laptop, but other machines need it     -> so store it in ECR
the image does not say how much CPU or which role it gets -> so write a task definition
a task definition is only a document, nothing runs yet    -> so ECS starts a task from it
a task that dies cannot start itself again                -> so an ECS service keeps N running
many services, and the machines they run on, need a group -> so they live in an ECS cluster
```

**Elastic Container Registry (ECR):** the store for images. `docker push` uploads an image there, and any machine with permission can pull it.

**Task definition:** the blueprint for a task, a JSON document. It stores:
- the image address in ECR, with its version tag, such as `.../order-service:v7`;
- CPU and memory;
- the port the app listens on;
- environment variables, and references to secrets (not the secret values);
- Identity and Access Management (IAM) roles: the task role (what the app may call, such as SQS) and the execution role (lets ECS pull the image and read the secrets);
- where the logs go, and the health check command.

**Task:** one running copy of the app, as a container started from the task definition. It stays up and serves many requests, like one host in the fleet. It is not an EC2 instance (a machine, which can run several tasks), and not a Lambda (started per event, section 6).

**ECS service:** holds the number, "keep 6 tasks running". It keeps comparing that number with what is really running, and starts new tasks from the blueprint when a container or a whole machine dies.

**ECS cluster:** a named group that services and their tasks run in, such as "production". With ECS on EC2 it also holds the instances the tasks run on. With Fargate it has no instances at all.

> [!NOTE]
> **Q:** What is a fleet? Is it an ECS cluster with EC2 instances added to it?
>
> **A:** "Fleet" is not an ECS setting, just the word for many machines or copies doing the same job. On EC2, the cluster's instances are a fleet of VMs, and the tasks are a fleet of copies of the app.

> [!NOTE]
> **Q:** How does ECS know which code to run?
>
> **A:** It never sees the source code. The task definition holds the image address, and the code is inside the image:
> ```
> code -> docker build -> image -> push to ECR
>                                     ^
>                                     | image address
> ECS service (keep 6) -> task definition -> pull the image -> start the container = task
> ```
>
> This is why a deployment is only a pointer change: push a new image, register a new revision of the task definition that points to it, and the service replaces the old tasks with new ones a few at a time.

### 3.1 Elastic Container Service on Elastic Compute Cloud (EC2) vs on Fargate

A task is a container, and a container needs a machine that someone provides, patches and adds to when it is full. ECS decides **what** runs, and EC2 or Fargate decides **where**.

**ECS on EC2:** you run EC2 instances and register them with the ECS cluster. A small ECS agent on each one reports its free CPU and memory and starts containers when ECS asks, so several tasks share one instance. You choose instance types, patch them, and keep room free. So there are **two layers of scaling**: more tasks when traffic grows, and more instances when the instances are full.

**Auto Scaling group:** a group of EC2 instances that AWS keeps at a set count, replacing an instance that dies. ECS on EC2 usually runs its instances in one.

**Capacity provider:** tells a cluster where its tasks get machines: Fargate, or an Auto Scaling group of EC2 instances. With an EC2 one, ECS grows the group when tasks have no room, and shrinks it when instances sit empty. A new instance takes a few minutes to boot.

**ECS on Fargate:** no instances. The task definition says "1 virtual CPU (vCPU) and 2 GB", and AWS runs each task in its own small VM that you never see. One layer of scaling (tasks), billed per second for the CPU and memory each task asked for.
```
ECS (the manager: what runs, how many)
 |
 +-- on EC2:      [your VM: task, task, task]  [your VM: task, task]      you scale VMs and tasks
 |
 +-- on Fargate:  [task]  [task]  [task]  [task]                          you scale tasks only
                  (each one in its own small VM that AWS manages)
```

> [!NOTE]
> **Q:** Is Fargate more expensive, and do GPU jobs need EC2?
>
> **A:** Per CPU-hour, Fargate costs more than the same EC2 capacity, and much more than discounted EC2. But on EC2 you also pay for half-empty instances and for the work of running them, so Fargate is often cheaper overall until the scale is large and steady. Fargate has no GPUs, so GPU work (video transcoding, machine learning) runs on ECS with GPU instances.
>
> | Factor             | Fargate                  | EC2                                            |
> |--------------------|--------------------------|------------------------------------------------|
> | Machines to manage | none                     | yours: patching, sizing, free room             |
> | Scaling            | tasks only               | tasks and instances                            |
> | Cost               | more per CPU-hour        | cheaper at large, steady scale, with discounts |
> | Hardware           | no GPUs                  | GPUs, or any instance type                     |
> | Task size          | up to 16 vCPU and 120 GB | as big as the instance                         |

> [!TIP]
> **Rule:** default to Fargate. Say EC2 for large, steady scale where cost matters, or for GPUs.

---

## 4. Stateless vs stateful services ⭐

ECS can kill, replace or add a task at any time, and a task's own disk and memory are lost with it. So a task must not be the only place that holds anything important.

**Stateless:** a task keeps nothing that another task would need. Files go to S3, orders to the database, and sessions to Redis. Any task can then serve any request.

> [!CAUTION]
> **Q:** A task saves an invoice to its own disk, `/invoices/123.pdf`, and then dies. ECS starts a new task from the same image. What happens when the user asks for invoice 123?
>
> **A:** Not found. The PDF was in the dead container's writable layer, and it was never in the image. It fails even when nothing dies: with 6 tasks, the load balancer sends most requests to a task that does not have the file. **Fix:** save it to S3, where every task can read it.

> [!NOTE]
> **Q:** Should the system be stateless in an interview design, and does that scale better under high traffic?
>
> **A:** Yes for the app servers, where it is the default choice. The whole system cannot be stateless: the state is not removed, it moves to stores built to hold it.
> ```
> load balancer -> app tasks (stateless)           more traffic: add tasks
>               -> RDS, DynamoDB, Redis (stateful) more traffic: replicas, caching, sharding
> ```
>
> - **Why stateless scales better:** a new task takes traffic as soon as it starts, because no data has to move to it. Losing one loses no data.
> - **Why stateful is harder:** each node owns some data, so adding or losing a node means copying or moving that data.
> - **Risk:** every request now reads its state over the network, and the load moves to the database. Adding tasks does not help once the database is the bottleneck.
> - **When the app itself must be stateful:** WebSocket servers, as in WhatsApp, because each open connection lives on one server. So Redis keeps a registry of which user is on which server.

---

## 5. Application Load Balancer and auto scaling ⭐

Stateless tasks can serve any request, but each task has its own IP address, and it changes every time ECS replaces the task. The gaps left, each answered by one part of this section:
```
users need one fixed address                          -> 5.1 an ALB sits in front
the ALB must know which tasks are alive               -> 5.2 health checks
traffic at 2 pm is 3x traffic at 3 am, and AZs fail   -> 5.3 auto scaling and spare tasks
a spike can arrive faster than new tasks start        -> 5.4 what happens under overload
```

### 5.1 Application Load Balancer and target group

**Application Load Balancer (ALB):** one public address in front of the tasks, which spreads requests across the healthy ones. It is a separate AWS service, not part of ECS: you create it and connect it to the ECS service. It can also send traffic to EC2 machines, Lambda functions or IP addresses.

**Target group:** the list of tasks the ALB can send requests to, and the place where ALB and ECS connect. The ECS service adds each new task to it and removes a task before stopping it, and the ALB reads the list.

- **Draining:** a task being removed gets no new requests but finishes the ones in progress, so deploys do not cut off users.
- **Routing by path:** it reads HTTP, so it can send `/orders/*` to the Order service and `/users/*` to the User service.
- **Runs in every AZ and scales itself,** so the load balancer is not a single point of failure.
- **Network Load Balancer instead:** works at the TCP level without reading HTTP. Use it for non-HTTP traffic, extreme throughput, or when clients need a fixed IP address.

### 5.2 Health checks: who checks whom

The ALB sends requests only to healthy tasks, so it needs to know which tasks are alive.

**Health check:** every few seconds the ALB calls each task's `/health`. After a few failures it stops sending that task requests.

> [!NOTE]
> **Q:** Does ECS health check the ALB, and the ALB the tasks?
>
> **A:** ECS never checks the ALB, because running the ALB is AWS's job. All the checks point at the tasks. The ALB decides whether a task is healthy and controls its traffic. ECS replaces the task. The ALB cannot start tasks and ECS does not serve traffic, so each needs the other.
> ```
> ALB  --- calls /health every few seconds --->  task
>                                                  |
> ECS  <--- "this task is unhealthy" --------------+
>  |
>  +--> stops the task, starts a new one, adds it to the target group
> ```

ECS also notices on its own when a container's main process exits, and can run an optional check inside the container, set in the task definition.

> [!CAUTION]
> **Q:** `/health` returns healthy only if RDS answers. RDS fails over and is unreachable for 60 seconds, so all 9 tasks fail `/health`. What happens?
>
> **A:** The tasks are running fine, but the check says they are not.
> - **ALB:** when every task in a target group is unhealthy, it fails open: it sends requests to all of them anyway, rather than to none. Users still get errors while the database is away.
> - **ECS:** it trusts the ALB, so it stops all 9 tasks and starts new ones. Those fail `/health` too, so they are replaced again.
> - **Result:** when RDS is back after 60 seconds, the tasks are all new and still starting, so a 60-second database blip becomes a longer outage of the whole service.

> [!TIP]
> **Rule:** keep `/health` shallow: it checks that the task itself can serve, not its dependencies. Handle a database error inside the request (return 503, retry), and alarm on the database separately. Requests that do not need the database, such as cached reads, then keep working.

### 5.3 Auto scaling and spare tasks for an Availability Zone failure

The ALB spreads traffic over the tasks that exist, but N is fixed, while traffic changes and AZs fail.

**Auto scaling:** changes the ECS service's number of tasks for you.
- **Target tracking:** "keep average CPU at 60%", with a minimum and a maximum number of tasks.
- **Out fast, in slowly:** adding quickly avoids slow pages, and removing slowly avoids adding and removing tasks over and over.
- **Slow to react:** a new task needs a minute or more. For a known spike, such as a sale at 12:00, scheduled scaling adds tasks beforehand.

**Surviving an AZ failure:** run enough tasks that the AZs left can carry peak traffic, because new tasks arrive too late.
- Tasks per AZ = tasks needed / (number of AZs - 1). Needing 6 across 3 AZs means 3 per AZ, so 9 in total.
- With only 6 tasks, losing an AZ leaves 4 doing the work of 6. They slow down, fail health checks, and are replaced one after another, so one AZ takes down the whole service.
- Target utilisation is the same safety margin: 9 tasks at 60% CPU, after losing 3, leave 6 tasks at 9 x 60% / 6 = 90%.

> [!CAUTION]
> **Q:** All the app's tasks run in one AZ, and RDS is Multi-AZ. That AZ goes down. What happens?
>
> **A:** The database survives, but every task was in the failed AZ, so users get errors. The fix is to run tasks in every AZ, but the two are spread differently:
> - **ECS is active-active:** tasks in every AZ serve traffic all the time, so the other AZs are already working when one fails, and the ALB's health checks move the traffic to them.
> - **RDS Multi-AZ is active-passive:** the standby takes no traffic. On failure it is promoted, typically in 1-2 minutes, and writes fail until then, so the app must retry and reconnect.
> - **ECS spreads tasks only across the AZs you give the service.** Given one AZ, it has nowhere else to start new tasks.
> ```
>             ALB (AZ a, b, c)
>            /       |        \
>      ECS (a) X   ECS (b)   ECS (c)      <- the ALB stops using a
>                      \       /
>      RDS primary (a) X -> standby (b) promoted
> ```

> [!NOTE]
> **Q:** On ECS on EC2, how many tasks fit on one instance, and how many instances does peak traffic need?
>
> **A:** Size each resource separately and take whichever runs out first, the same rule as for storage vs throughput in estimates:
> ```
> tasks per instance = min(instance vCPU / task vCPU, instance memory / task memory)
>                    = min(4 / 1, 16 GB / 2 GB) = min(4, 8) = 4          (CPU runs out first)
>
> tasks for peak     = peak requests/sec / requests/sec one task handles   (found by load testing)
>                    = 3,000 / 500 = 6, so 9 across 3 AZs to survive losing one (above)
> instances          = 3 tasks per AZ / 4 per instance -> 1 per AZ, 3 in total
> ```
> Then add room: a rolling deploy starts new tasks before stopping old ones, and a spike needs space at once. So keep the instances about 80% full (the capacity provider's target), which here means 2 per AZ.

### 5.4 Overload: when new tasks have no room

Auto scaling asks for tasks, but a task needs a machine with free room, and on ECS on EC2 that room can run out. New tasks then wait as pending while the capacity provider adds instances, which takes a few minutes, and the running tasks take all the traffic meanwhile. On Fargate a task starts in about a minute, with no instance to wait for. **Fix on EC2:** keep spare room (the capacity provider's 80% target), so a spike can start tasks at once.

> [!NOTE]
> **Q:** While the new tasks are pending, where do requests go? Are they rejected?
>
> **A:** Pending tasks are not in the target group yet, so the ALB never sends them anything. Every request goes to the tasks already running, and the ALB does not reject for load. The overloaded tasks queue the requests, so responses slow down. Then some fail: they wait past a timeout, the app refuses them when its queue is full (503), or a task runs out of memory and dies, which leaves even fewer tasks.

> [!NOTE]
> **Q:** All tasks are full, every instance is full, and there is no capacity provider. Requests come through API Gateway, which gives up after about 30 seconds (section 7). What happens?
>
> **A:** Auto scaling asks for more tasks, but they stay pending until someone adds instances by hand.
> - Requests queue on the running tasks. Those waiting more than about 30 seconds get a 504 from API Gateway, but the task may still finish them afterwards. So a "failed" `POST /orders` may have created the order, and the user's retry creates a second one, unless the API takes an idempotency key (section 8.2 of `networking.md`).
> - Users retry, which adds load and makes it worse.
> - **Shed load:** an app that refuses at once with 503 when its queue is full keeps its capacity for requests it can finish, which beats making everyone wait 30 seconds and fail.
> - **Throttle at the door:** an API Gateway rate limit set to what the backend can handle sends a fast 429 to the excess.
> - **Clients:** retry with exponential backoff and jitter (random waits that grow), and send an idempotency key.

---

## 6. Lambda, and Lambda vs Elastic Container Service ⭐

With ECS you run a fleet: you decide that 9 tasks should run, and you pay for them every second, busy or idle. That suits an API with traffic all day. It does not suit rare or spiky work, such as making a thumbnail when a photo lands in S3 (50 times an hour, 2 seconds each): a task would sit idle most of the day, and auto scaling takes minutes to react to a burst of 500 uploads.

**Lambda:** AWS runs your function once per event, as many copies in parallel as needed, and bills only the milliseconds it runs. With no events nothing runs, and nothing is billed. It is serverless: you answer "what happens when this event occurs?", never "how many copies should run?".

> [!NOTE]
> Stateless and serverless are different ideas. **Stateless** is about your code: it keeps nothing between requests that another copy would need. **Serverless** is about who runs the servers: you never choose, size or count machines, it scales by itself, and you pay for use. So a serverless service can hold state (DynamoDB stores your data), and a stateless app can run on servers you manage (ECS on EC2).

| Service               | Serverless?                                              | Holds state?                         |
|-----------------------|----------------------------------------------------------|--------------------------------------|
| Lambda                | yes                                                      | no, and it must be stateless         |
| ECS on Fargate        | yes, no machines, but you still pick task count and size | no, if you design the app stateless  |
| ECS on EC2, plain EC2 | no, you manage the machines                              | no, if you design the app stateless  |
| API Gateway           | yes                                                      | no                                   |
| S3                    | yes                                                      | yes, files                           |
| DynamoDB (on-demand)  | yes                                                      | yes, items                           |
| SQS                   | yes                                                      | yes, messages until they are deleted |
| SNS                   | yes                                                      | no, it delivers and keeps nothing    |
| RDS                   | no, you pick the instance size                           | yes, tables                          |
| Aurora Serverless v2  | yes, capacity scales by itself                           | yes, tables                          |
| ElastiCache (Redis)   | no, you pick nodes (a serverless option exists)          | yes, in memory                       |

> [!TIP]
> **Rule:** make your own compute stateless, and keep the state in managed stores, many of which are serverless.

**What you give AWS:** one handler function, not an app listening on a port. AWS calls it and passes the event in:
```python
s3 = boto3.client("s3")              # setup code: runs once per copy, then reused

def handler(event, context):         # runs once per event
    make_thumbnail(event["Records"][0]["s3"]["object"]["key"])
```

The settings are the Lambda version of a task definition:
- **Runtime:** Java, Python, Node.js, Go and others, or a container image.
- **Memory:** 128 MB to 10 GB. CPU grows with memory, so more memory also runs faster.
- **Timeout:** at most 15 minutes.
- **IAM role:** what the function may call, like an ECS task role.
- **Trigger:** what calls it: an HTTP request through API Gateway or an ALB, a file in S3, messages in SQS, a DynamoDB change, or a schedule.

### 6.1 One copy's life: cold and warm starts

Each copy runs in a small isolated VM that AWS manages:
```
event, no free copy -> start the environment, load code, start runtime, run setup code  <- cold start
                    -> run handler(event)
handler returns     -> the copy is frozen and kept for a while
next event          -> reuse the frozen copy, run handler only                           <- warm start
idle for a while    -> AWS destroys the copy
```

- **Cold start:** the delay before a new copy's first event, about 100 ms to over a second. Java is on the slow end, because it starts the Java virtual machine.
- **This is why** clients and database connections go in the setup code: they are made once per copy and reused. Inside the handler, they are made again on every event.
- **Stateless:** a copy can be destroyed at any time, so memory and `/tmp` are not storage, the same rule as the invoice PDF on an ECS task.

### 6.2 Concurrency: how Lambda scales

One copy handles **one event at a time**, while one ECS task handles hundreds of requests at once. So:
```
copies running = events per second x seconds per event = 200/sec x 0.5 s = 100 copies
```

- **Fast:** from 0 to hundreds of copies in seconds, with no minute-long wait as with auto scaling.
- **Risk:** a burst of events becomes a burst of copies, and every copy calls whatever sits behind it, such as a database.
- **Account limit:** by default 1,000 copies at once per region, shared by all functions. Above it, new events are throttled (refused for now).
- **Reserved concurrency:** set on one function. It is a cap ("never more than 50 copies") and a guarantee that those 50 are always available to it.

> [!CAUTION]
> **Q:** 1 million orders land in SQS. The Lambda consumer scales to 1,000 copies, each opening a connection to RDS, which accepts at most 500. What happens, and what is the fix?
>
> **A:** Copies past the limit cannot connect, so their batches fail. The messages come back after the visibility timeout and are retried, and after enough failures valid orders end up in the dead-letter queue (DLQ). The database is also overloaded, which slows down the copies that did connect.
> - **Cap the copies,** below the database's limit, not at it: the API and admin tools need connections too, and the database's CPU may give out before its connection limit. On an SQS trigger, set the trigger's maximum concurrency rather than only reserved concurrency, because throttled copies still take messages from the queue and push them towards the DLQ.
> - **The queue absorbs the rest:** extra orders wait in SQS, and the capped copies stay warm, taking one batch after another. A few minutes of delay is fine for async work.
> - **RDS Proxy:** a pool between Lambda and RDS, so many copies share fewer database connections.
> - **Async only:** this works because nobody waits for the result. The user-facing API takes the order, puts it in SQS and replies "received" at once.

### 6.3 Three ways Lambda is called

The way it is called decides what happens when it fails or is throttled:

| Way          | Example                       | On failure or throttling                                              |
|--------------|-------------------------------|-----------------------------------------------------------------------|
| Synchronous  | API Gateway waits for a reply | the caller gets the error at once, and retrying is the caller's job   |
| Asynchronous | S3 event, SNS message         | Lambda queues the event, retries twice, then sends it to a DLQ if set |
| Polling      | SQS, DynamoDB Streams         | Lambda reads the source for you, and unprocessed messages wait in it  |

With SQS, Lambda deletes a batch on success, failed messages reappear after the visibility timeout, and repeated failures go to the queue's DLQ. So polling is the safest of the three.

### 6.4 Choosing Lambda or Elastic Container Service in a design

- **Traffic shape:** rare or spiky, and idle in between → Lambda. Steady all day → ECS, because a busy task serves thousands of requests for a fixed price, while Lambda bills every request.
- **Run time:** over 15 minutes → ECS, such as transcoding a long video in one go.
- **Latency:** a user-facing API with a strict latency target → ECS, because cold starts cause spikes.
- **Connections:** WebSockets or other long-lived connections → ECS, because a Lambda copy only lives for one event.
- **What it calls:** many copies open many database connections. Behind RDS, either cap the copies or use ECS.
- **Ops effort:** little to run and patch → Lambda.

> [!TIP]
> **Rule:** Lambda for event-driven glue around the system (uploads, queue consumers, schedules), ECS for the core API with steady traffic.

---

## 7. API Gateway, Application Load Balancer and CloudFront ⭐

An API gateway is one front door that does routing, auth, rate limiting and logging for all services (section 11.1 of `networking.md`). The ALB also routes by path, but it only spreads traffic: it does not know the caller, limit a client or check the request.

**AWS API Gateway:** a managed API front door. You define routes such as `POST /orders`, and each route calls a Lambda, an HTTP backend, or a service in your private network. On each request it can:
- check the caller: validate a JSON Web Token (JWT), or run a small Lambda authorizer that says yes or no;
- limit each client: an API key per partner, with a rate limit and a monthly quota, which an ALB cannot do;
- validate and reshape the request before your code runs;
- call Lambda directly, which gives the serverless API: `API Gateway -> Lambda -> DynamoDB`.

Types:
- **REST API:** every feature, including API keys, usage plans, validation and caching.
- **HTTP API:** cheaper and faster, with JWT and Lambda support. The default unless you need the extras.
- **WebSocket API:** keeps the connections open for you and calls a Lambda per message, which solves "a Lambda copy cannot hold a connection".

Limits that drive the design:
- **About 30 seconds per request by default.** A slower backend gets an error, so slow work must be async (7.1).
- **Billed per request,** so at very high steady traffic it costs more than an ALB, which is billed mostly by the hour.
- **An account rate limit,** by default 10,000 requests/sec per region, shared by all APIs.

| Situation                                         | Pick                                      |
|---------------------------------------------------|-------------------------------------------|
| Serverless API on Lambda                          | API Gateway                               |
| Public API for partners, with API keys and quotas | API Gateway                               |
| Your own app's API on ECS, high steady traffic    | ALB                                       |
| API features and ECS behind them                  | API Gateway -> private link -> ALB -> ECS |

**CloudFront:** AWS's content delivery network (CDN), covered in section 9 of `networking.md`. In an AWS design it sits first:
```
user -> CloudFront -> S3                       (images, videos, JS files)
                   -> API Gateway -> Lambda    (API)
                   -> ALB -> ECS               (API)
```

- **Private S3 behind it:** the bucket stays private and only CloudFront may read it, so users cannot skip the CDN.
- **Signed URLs:** time-limited links for private or paid content, like S3 presigned URLs.
- **Web application firewall (WAF):** a firewall on CloudFront, the ALB or API Gateway. It blocks attack patterns, bad IP addresses, and clients sending too many requests, before they reach your servers.

### 7.1 Asynchronous request: a 2-minute job behind a 30-second API

> [!CAUTION]
> **Q:** "Download my yearly report" goes through API Gateway to a Lambda that takes 2 minutes to build the PDF. What do users see, and how do you redesign it?
>
> **A:** After 30 seconds API Gateway returns a 504 error, while the Lambda keeps running and its result reaches nobody. Users click again and start a second 2-minute job. The fix is to answer at once and do the work in the background.
>
> An async API is a promise across the network. In code, an async call returns a promise at once, and the caller awaits it later. Here, the server returns a **job ID** at once, and the client checks it later:
> ```
> POST /reports {year}       -> Lambda: PDF already in S3?
>                                 yes -> 200 + signed URL                       (my caching idea)
>                                 no  -> job row (PENDING) in DynamoDB, message to SQS
>                                     -> 202 Accepted + jobId                   (in under 100 ms)
> SQS -> worker Lambda (up to 15 min) -> PDF to S3 -> job row: DONE + S3 key
> GET /reports/jobs/{jobId}  -> PENDING, or DONE + signed URL
> ```
>
> - **Caching in S3** (my idea): a report for a finished year never changes, so build it once and keep it. Storage is cheap, and an S3 lifecycle rule moves old reports to a cheaper storage class or deletes them after N days. The current year changes, so it is rebuilt.
> - **Double click:** make the job ID `userId + year`, and create the job row with a conditional write, so a second click returns the same job instead of starting another.

> [!NOTE]
> **Q:** How does the server tell the user that the report is ready, when it does not know the user's IP address?
>
> **A:** It does not reach out. The client opens every connection, and the server answers on it:
> - **Polling:** the client calls `GET /reports/jobs/{jobId}` every few seconds. Simplest, and enough for a 2-minute job.
> - **WebSocket or server-sent events:** the client keeps a connection open, and the server sends "done" on it.
> - **Push notification or email:** for a user who has left the screen. It carries "your report is ready", and the app then fetches the link.

---

## 8. Relational Database Service, Aurora, and the comparison with DynamoDB ⭐

Stateless tasks moved all the state into the database (section 4), so it is the one part that must never lose data, and the hardest to scale:
```
tasks are stateless, so all state sits in the database
running it yourself makes backups, patches, replication and failover your job -> RDS
RDS replicas each keep their own disk, so they lag and failover is slow        -> Aurora
one writer caps write scale, and many workloads are only lookups by key        -> DynamoDB
```

**RDS:** Postgres, MySQL and a few other databases, run by AWS. It is the same Postgres, so indexes, transactions and query plans work as in `databases.md`.
- **AWS does:** installation, patching, daily backups with point-in-time restore (back to any second in the last N days), replication, failover, monitoring.
- **You do:** pick the instance size, design the schema and indexes, write good queries, and move to a bigger instance when needed.
- So RDS is managed but not serverless: you still pick and pay for an instance of a fixed size, like an EC2 instance type.

### 8.1 Multi-Availability Zone deployment vs read replicas

Both make copies of the database, for different reasons.

**Multi-AZ:** a standby copy in another AZ, written **synchronously**: the primary confirms a commit only after the standby has it. It takes no traffic (active-passive, 5.3). On failure RDS promotes it and moves the database address to it, so the app only retries the writes that failed during the switch, and no committed write is lost.

**Read replica:** a copy that serves reads, updated **asynchronously**, so it can lag a moment behind, which causes the read-your-own-writes problem (section 13.2 of `databases.md`). With 90% reads, send reads to replicas and keep the primary for writes. A replica can also sit in another region, near users there.

| Question              | Multi-AZ standby                   | Read replica                     |
|-----------------------|------------------------------------|----------------------------------|
| Why it exists         | survive a failure                  | handle more reads                |
| Copy type             | synchronous: a commit waits for it | asynchronous: it can lag         |
| Serves traffic?       | no, it only waits                  | yes, reads only                  |
| When the primary dies | promoted automatically, in 1-2 min | promoted only if someone does it |

> [!TIP]
> **Rule:** production usually has both: Multi-AZ so a failure loses nothing, and replicas once reads outgrow one instance.

**Recovery time objective (RTO):** how long the system may be down after a failure. **Recovery point objective (RPO):** how much recent data it may lose, measured in time. Multi-AZ gives an RPO of zero and an RTO of 1-2 minutes.

> [!CAUTION]
> **Q:** To save money, Multi-AZ is off, and one read replica in another AZ is kept "for emergencies". The primary's AZ goes down. What happens to writes, and could orders be missing after the replica is promoted?
>
> **A:** Both RTO and RPO get worse.
> - **Writes fail at once:** new orders get connection errors or timeouts, not a silent drop. Reads that go to the replica keep working.
> - **Downtime is far longer than 2 minutes:** nothing fails over by itself, so someone must get an alarm, decide, and promote the replica, which itself takes minutes. The replica also has its own address, so the app must be pointed at it. Expect tens of minutes.
> - **Orders go missing:** the replica was copied asynchronously, so the last orders committed before the failure may never have reached it. Those users saw "order placed", and after the promotion their orders do not exist.
> - **Fix:** turn Multi-AZ back on: synchronous copy (no loss), automatic failover, same address. For a db.r6g.xlarge it adds about $330 a month, little next to losing orders. Aurora also avoids both problems, because its replicas share the storage and are promoted automatically in under 30 seconds.

### 8.2 Relational Database Service limits, and Aurora

Limits that come up in interviews:
- **One writer:** every write goes to one primary, so write volume is capped by the biggest instance. Beyond it, shard (8.3) or use a database that spreads writes by design.
- **Connections:** limited by the instance's memory, usually hundreds to a few thousand. This is why 1,000 Lambda copies broke it (6.2), and why RDS Proxy exists.
- **Scaling up** means changing the instance, which causes a short failover. It is not instant like adding an ECS task.

In plain RDS, the primary, the standby and each replica have their own disk, and changes stream between them. That is why replicas lag and failover takes a minute or two.

**Aurora:** compatible with Postgres and MySQL, so the app does not change, but AWS rebuilt the storage. Storage is one shared layer that keeps 6 copies of the data across 3 AZs, and the primary and up to 15 replicas all read from it instead of keeping their own copies. So:
- replica lag is usually under 100 ms, because replicas read the same storage instead of copying it;
- failover is typically under 30 seconds, because a replica only takes over the writer role, with nothing to catch up;
- storage grows by itself;
- it survives losing a whole AZ, because the data is already in 3 AZs.

- **Aurora Serverless v2:** adjusts its capacity to the load, so you do not pick a size.
- **Aurora Global Database:** copies data to other regions in about a second, to survive losing a region.

> [!TIP]
> **Rule:** Aurora Postgres is a safe default for relational data on AWS. Plain RDS when cost matters more than fast failover.

### 8.3 Relational Database Service vs DynamoDB: how to choose

DynamoDB uses the Cassandra model (`Cassandra.md`): a partition key decides where data lives, a sort key orders it, and the table is designed around its queries. It is AWS's managed, serverless version, so the choice is SQL vs NoSQL with AWS details.
- **DynamoDB** when the access patterns are known lookups by key ("user by ID", "this user's last 20 orders"). Latency stays at a few ms at any scale, and with no connections to run out of, it pairs well with Lambda.
- **RDS or Aurora** when the data is relational and needs flexibility: joins, unplanned queries, reports ("revenue by city last month"), transactions across many rows. In DynamoDB a new query pattern often means a new index or a redesign.

| Factor       | DynamoDB                                      | RDS / Aurora                             |
|--------------|-----------------------------------------------|------------------------------------------|
| Queries      | known in advance, by key                      | flexible: joins, ad hoc queries, reports |
| Write scale  | spreads across partitions automatically       | one writer; shard by hand beyond it      |
| Transactions | up to 100 items, no joins                     | full SQL transactions                    |
| Operations   | serverless, nothing to size                   | pick and resize instances                |
| Connections  | none to manage (HTTPS calls)                  | limited; RDS Proxy with Lambda           |
| Typical data | sessions, carts, idempotency keys, job status | orders, payments, users, inventory       |

> [!TIP]
> **Rule:** real systems often use both. In 7.1 the job status went in DynamoDB (a key lookup), while orders belong in Aurora: they are relational, need atomicity, consistency, isolation and durability (ACID) transactions, and feed reports.

> [!NOTE]
> **Q:** Is a DynamoDB lookup or write by key faster than RDS or Aurora? Is the win NoSQL vs SQL?
>
> **A:** For one request at low traffic they are about equal, and RDS can be slightly faster: a Postgres primary-key lookup through a B-tree, often from memory, takes about 1-2 ms including the network, and DynamoDB a few ms. DynamoDB wins at scale: Postgres has one writer (8.2), so more traffic needs a bigger instance and then sharding by hand, while DynamoDB adds partitions by itself, so latency stays flat at 100 or 1,000,000 requests/sec. The real reason is a trade, not the label "NoSQL":
> ```
> DynamoDB gives up:  joins, queries across many keys, ad hoc queries
> so it can:          send every request to ONE partition, chosen by its key
> which means:        AWS can spread the data over as many machines as needed
> ```
>
> - **Hot key:** one partition key goes to one partition, which takes about 1,000 writes/sec and 3,000 reads/sec for 1 KB items. A celebrity counter or a flash-sale product hits that limit while the rest of the table idles. The fix is the key design, such as spreading writes over `productId#1` to `productId#10`.
> - **Read consistency:** reads are eventually consistent by default, at half the cost. Strongly consistent reads are an option. Reading the RDS primary is always strong.
> - **DAX:** a cache in front of DynamoDB that answers reads in microseconds, like Redis in front of a database.

> [!NOTE]
> **Q:** What do DynamoDB on-demand and provisioned mean?
>
> **A:** Two ways to size and pay for a table's throughput. Throughput is counted in units: one write capacity unit is one write per second of up to 1 KB, and one read capacity unit is one strongly consistent read per second of up to 4 KB, or two eventually consistent ones.
> - **Provisioned:** you set the capacity, such as 1,000 write units and 5,000 read units, and pay for it every hour, used or not. Traffic above it is throttled: refused, and retried by the AWS software development kit (SDK). Short bursts are allowed, paid for by up to 5 minutes of unused capacity. Auto scaling moves the setting towards a target, such as 70% busy, but takes minutes, and decreases are limited per day. It is the ECS model: a fleet you size.
> - **On-demand:** nothing to set, you pay per request. It handles up to double its previous peak at once; a much bigger sudden jump can be throttled briefly. It is the Lambda model: pay per event.
> - **Price:** the same work costs about 3.5x more on-demand than fully used provisioned capacity. So on-demand is cheaper when provisioned capacity would average below about 30% busy.
> - **Choose:** new, unknown or spiky traffic → on-demand. Steady, predictable traffic → provisioned with auto scaling. A table can switch modes once every 24 hours.

> [!NOTE]
> **Q:** What is partitioning by key, and how does DynamoDB find the partition for a key? Do Cassandra and others do this?
>
> **A:** The table is split into partitions, each a slice of the data on its own machines, and the partition key decides which slice an item belongs to, so a request never has to ask every machine. It takes two steps, as with Redis slots:
> ```
> PutItem(userId = "u42")
>  -> request router -> hash("u42") = 0x7A3F...
>  -> stored partition map: "0x6000... to 0x8000... = partition P7"
>  -> P7's leader writes it, copies it to 2 other AZs, replies once 2 of 3 have it
> ```
>
> - In DynamoDB's API the partition key is called the `HASH` key and the sort key the `RANGE` key.
> - The map is stored, never a second hash or `% node_count`, so AWS can split a partition (past about 10 GB, or when it gets too much traffic) by updating the map, without moving other keys.
> - **Sort key:** items with the same partition key sit together, sorted by it, so "newest 20 orders of u42" reads one partition in order.
> - Writes and strongly consistent reads go to the leader. Eventually consistent reads can use any copy.
>
> | Database      | Key -> number              | Number -> node                                            |
> |---------------|----------------------------|-----------------------------------------------------------|
> | DynamoDB      | internal hash              | stored map of hash ranges to partitions                   |
> | Cassandra     | Murmur3 hash -> token      | token ring, consistent hashing (`Cassandra.md` section 4) |
> | Redis Cluster | CRC16 % 16,384 -> slot     | stored map of slots to nodes                              |
> | Kafka         | hash(key) % partitions     | each partition has a leader broker                        |
> | MongoDB       | hash or range of shard key | config servers map chunks to shards                       |
> | Postgres      | nothing built in           | shard by hand, as in Payments, or with an add-on          |
>
> - **Hash partitioning** spreads keys evenly, but neighbouring keys land far apart, so a range query ("users A to C") asks every partition.
> - **Range partitioning** (MongoDB ranges, Bigtable, HBase) keeps keys in order for range scans, but sequential keys such as timestamps all hit the last partition.

> [!NOTE]
> **Q:** If I shard my SQL database well, does it perform as well as DynamoDB or Cassandra?
>
> **A:** In throughput and latency, yes: YouTube runs on sharded MySQL (Vitess) and Facebook on thousands of MySQL shards. What changes is who does the work. The Payments design built only the routing (`hash % 8192` logical shards and a mapping table):
>
> | Job                                  | DynamoDB               | Sharded SQL                                  |
> |--------------------------------------|------------------------|----------------------------------------------|
> | Route a key to its shard             | built in               | you build it (Payments: mapping table)       |
> | Split a shard that is too big or hot | automatic              | you move data between live databases         |
> | Replicas and failover                | built in, 3 AZs        | per shard: N shards are N primaries to watch |
> | Schema change                        | none (no fixed schema) | run on every shard, safely                   |
> | Query across shards                  | not offered            | fan out to every shard and merge             |
> | Transaction across shards            | up to 100 items        | two-phase commit or a saga, slow and complex |
>
> - Sharding costs SQL what made it attractive: joins and transactions work only inside one shard. So well-sharded SQL is DynamoDB's model with full SQL inside each shard, which is why the shard key keeps related data together (Payments shards by `payerId`, so a payer's transactions stay on one shard).
> - Tools do the routing and resharding: Vitess (MySQL), Citus (Postgres), and Aurora Limitless Database on AWS.
> - **Choose:** access by key and huge → DynamoDB. Relational, ACID and huge writes → sharded SQL, with a shard key that keeps each transaction on one shard. Relational and one instance is enough → plain Aurora; do not shard until you must.

---

## 9. Messaging: Simple Notification Service, EventBridge, Kinesis, Step Functions ⭐

Services already talk without calling each other through SQS (a queue: each message to one consumer, deleted when done, with retries and a DLQ) and Kafka (a log: every consumer group reads everything, in order per partition, with replay). Each service here fills a gap those leave:
```
one job, one worker                                  -> SQS (AWS_SQS.md)
one event, several services must each get it         -> SNS, with an SQS queue per service
many event types, many teams, routing by content     -> EventBridge
a huge ordered stream, replay, many readers          -> Kinesis, AWS's Kafka-like log
a process of many steps, with retries and undo       -> Step Functions
```

The running example is the order system: when an order is placed, payment, inventory and email must all react.

### 9.1 Simple Notification Service: one event, many receivers

**SNS:** a topic. A producer publishes once, and SNS pushes a copy to every subscriber: SQS queues, Lambdas, HTTP endpoints, email, SMS, mobile push. It stores nothing, so the standard pattern puts one SQS queue behind it per consumer, and a slow email service never delays payment (section 14 of `Kafka.md` has the full fan-out):
```
Order service -> SNS "OrderPlaced" -> SQS payment   -> Payment worker
                                   -> SQS inventory -> Inventory worker
                                   -> SQS email     -> Email Lambda
```

- **Filter policy:** a subscriber receives only matching messages, such as orders over $1,000.
- **Many producers:** any service the topic's access policy allows can publish to it, and producers do not know the subscribers.

### 9.2 EventBridge: routing many events across many teams

With 40 services and 200 kinds of events, SNS needs many topics, and every publisher must know which topic each consumer reads. EventBridge turns that around.

**EventBridge:** an event bus. Producers put events on the bus, and each consumer adds a **rule** that matches events by their content and names a **target** to receive them:
```
Order service    ┐                         ┌ rule A: OrderPlaced, total > 1000  -> Step Functions
Payment service  ├-> PutEvents -> bus  ->  ├ rule B: all refunds                -> SQS -> Refund worker
Stripe (SaaS)    ┘                         └ rule C: payment failed             -> Lambda -> alert
```

- **Many producers and consumers:** any service with IAM permission puts events on a bus, and each consumer adds its own rules (by default 300 per bus, each with up to 5 targets). An event matching 3 rules is copied to each rule's targets.
- **Buses:** the default bus gets AWS services' own events (such as "an EC2 instance stopped"), custom buses are often one per business domain, and partner buses receive events from software as a service (SaaS) products.
- **Targets:** Lambda, SQS, Step Functions, other AWS accounts, any HTTP API.
- **Archive and replay:** keep past events and send them again, such as after fixing a consumer bug.
- **EventBridge Scheduler:** runs things at a set time, "daily at 2 am" or once "in 24 hours", for millions of schedules.

> [!NOTE]
> **Q:** What are "events from SaaS", such as Zendesk or Shopify?
>
> **A:** SaaS is another company's product used over the internet: Zendesk (customer support tickets), Shopify (online stores), Stripe (payments). Things happen in their systems that yours cares about, such as "a customer asked for a refund" or "a card payment failed". Usually they call your webhook (section 10.4 of `networking.md`), so you build, secure and scale an endpoint. With EventBridge, the SaaS company puts the event straight onto a partner bus in your AWS account, and rules route it like your own events:
> ```
> webhook:      Stripe -> POST https://you.com/stripe-events      (your endpoint: uptime, signatures, bursts)
> EventBridge:  Stripe -> partner bus in your account -> rules -> SQS / Lambda / Step Functions
> ```

| SNS vs EventBridge   | SNS                                           | EventBridge                                          |
|----------------------|-----------------------------------------------|------------------------------------------------------|
| Usual shape          | one topic per kind of event                   | one bus for many kinds of events                     |
| How consumers choose | subscribe to the topic, optional filter       | a rule matching any field of the event               |
| Targets              | SQS, Lambda, HTTP, email, SMS, mobile push    | Lambda, SQS, Step Functions, other accounts, any API |
| Strength             | very high volume, low latency, simple fan-out | flexible routing, SaaS events, archive and replay    |

> [!TIP]
> **Rule:** one kind of event with simple fan-out → SNS. Many teams sending and receiving many kinds of events → EventBridge.

### 9.3 Kinesis: AWS's Kafka-like stream

SNS and EventBridge deliver and forget, and SQS deletes a message once processed. A stream such as app clicks, GPS pings or logs must be kept, read in order by several systems at their own pace, and re-read later, which is Kafka's model.

**Kinesis Data Streams:** AWS's managed stream. A stream is split into **shards** (Kafka's partitions): the partition key is hashed to pick the shard, order holds per shard, and a consumer tracks its position by sequence number (Kafka's offset).
- **Shard limits:** 1 MB/sec or 1,000 records/sec in, 2 MB/sec out, so a stream is sized by counting shards. On-demand mode adds shards by itself.
- **With Lambda:** Lambda reads each shard in order, one batch at a time. A batch that keeps failing is retried and blocks its whole shard (a poison pill), so set a maximum number of retries, split failing batches to find the bad record, and send failures elsewhere.
- **Firehose:** delivers a stream to S3 or a warehouse with no consumer code, the usual way to archive clickstream data.

> [!NOTE]
> **Q:** Is Kinesis just Kafka on AWS?
>
> **A:** In model yes, and partition keys, order per shard, replay, hot keys and idempotent consumers all work as in `Kafka.md`. But it has its own API, so Kafka code does not run on it. Real Kafka on AWS is **Amazon Managed Streaming for Apache Kafka (MSK)**.
>
> | Topic           | Kafka (and MSK)                                 | Kinesis                                                                         |
> |-----------------|-------------------------------------------------|---------------------------------------------------------------------------------|
> | Capacity        | depends on the brokers you size                 | fixed per shard                                                                 |
> | Consumer groups | built in, with rebalancing                      | not built in: a client library tracks shards in a DynamoDB table, or use Lambda |
> | Retention       | any length                                      | 24 hours by default, up to 365 days                                             |
> | Log compaction  | yes                                             | no                                                                              |
> | Exactly-once    | yes, with idempotent producers and transactions | at-least-once only, so consumers must be idempotent                             |
> | Running it      | MSK: you still size brokers                     | nothing to run                                                                  |

> [!TIP]
> **Rule:** Kinesis for an AWS-native stream feeding Lambda, analytics or S3. MSK when you need Kafka itself: compaction, exactly-once, Kafka Streams, or existing Kafka code.

### 9.4 Step Functions: a process of many steps

Services that react to events on their own are **choreography**: each knows its own part, and nobody sees the whole process. That breaks down when steps depend on each other. In a refund (reverse the payment, put items back in stock, email the customer), if restocking fails after the payment was reversed, someone must retry, notice it is stuck, and undo the earlier steps.

**Step Functions:** **orchestration**. One state machine describes the whole process, and AWS runs it step by step:
- each step calls a Lambda or an AWS service, or waits for a callback;
- retries with backoff are declared per step, not coded in every service;
- on failure it runs undo steps, such as refunding a payment: the saga pattern, the alternative to two-phase commit (`databases.md`);
- it can wait hours or days, such as for a human to approve a large refund, and AWS keeps the state;
- each run's current step and history are visible, so "where is order 123 stuck?" has an answer.

- **Standard:** up to a year per run, each step runs exactly once, priced per step.
- **Express:** high-volume runs of up to 5 minutes, cheaper per run.

> [!TIP]
> **Rule:** events (SNS, EventBridge) when services can react independently. Step Functions when steps must run in order, with retries and undo, and someone needs to see the whole process.

### 9.5 Choosing, and the order system with all of them

```
POST /orders -> Order service (ECS) -> Aurora
                     |
                     v
             EventBridge bus "OrderPlaced"
              | all orders          | total > $1,000            | all orders
              v                     v                           v
          SQS -> Payment       Step Functions: fraud check   SQS -> Email (Lambda)

app clicks -> Kinesis -> analytics, fraud signals, Firehose -> S3 archive
```

### 9.6 Publishing an event reliably: the transactional outbox

> [!CAUTION]
> **Q:** The Order service commits the order to Aurora, then publishes "OrderPlaced" to EventBridge. The task crashes between the two. What happens, and what is the fix?
>
> **A:** The order is saved, but no event was sent, so payment, inventory and email never hear of it. The user sees "order placed" and nothing happens. EventBridge's archive and replay cannot help, because replay only resends events that reached the bus. Writing to two systems with no shared transaction is the **dual-write problem**, and publishing first fails the other way: an event for an order that was never saved.
>
> **Fix (my idea): the transactional outbox.** Record the event in the same database, in the same transaction as the order, then publish it separately:
> ```
> one transaction:  INSERT order  +  INSERT outbox row (event, status = PENDING)    -> both or neither
> relay, every second:  read PENDING rows -> publish to EventBridge -> mark SENT
> task crashes:     the row stays PENDING, so the relay sends it later
> ```
>
> - **Same transaction is the key:** two separate writes would recreate the crash gap. One transaction makes "order saved" and "event recorded" happen together.
> - **A separate outbox table,** indexed on status, so the relay never scans the orders table.
> - **Duplicates:** if the relay crashes after publishing but before marking SENT, the event goes out twice. So delivery is at-least-once, and consumers dedupe by event ID (idempotent consumers).
> - **Change data capture (CDC) instead of polling:** the relay can read the outbox from the database's write-ahead log instead of querying it, as the Payments design does with Postgres, Debezium and Kafka. With DynamoDB, DynamoDB Streams plays that role.

> [!NOTE]
> **Q:** What does "consumers dedupe by event ID" mean? Is it the same as idempotency?
>
> **A:** No. The two terms are used together but name different things.
>
> **Idempotency:** a property of an operation: doing it once or many times leaves the same result as doing it once. `SET status = 'PAID'` and an HTTP PUT are idempotent. `balance = balance + 100` and "send an email" are not, because each repeat adds money or sends another email.
>
> **Deduplication:** a technique: notice that an item was already seen, usually by its unique ID, and skip the repeat, so it is handled once. **Dedupe** is the everyday short form, used as a verb: "consumers dedupe by event ID".
>
> **How they relate:** idempotency is the goal, and deduplication is one way to reach it. Deduplication makes a non-idempotent operation safe to repeat, while an operation that is already idempotent needs no deduplication.
>
> **Idempotency key:** an ID sent with a request, so the receiver can dedupe it, such as the key sent with a card charge to the provider.
>
> In the outbox, the outbox row's ID becomes the event ID, so a resent event carries the same ID. The consumer dedupes with the outbox trick again, two writes in one transaction:
> ```
> one transaction:  INSERT processed_events(event_id)  (unique)  +  the consumer's own work
> first time:       both succeed together
> repeat event:     the INSERT hits the unique constraint -> roll back -> already done, skip
> ```
>
> - If the "seen" record and the work were separate writes, a crash between them would lose the work or do it twice.
> - With DynamoDB, the same check is a conditional write that succeeds only if the event ID is new.
> - A call outside the database, such as charging a card, cannot join the transaction, so it carries an idempotency key that the other service dedupes on.
> - The full version, with each crash point, is in section 8.2 of `Kafka.md`.

> [!NOTE]
> **Q:** An API inserts a row into a table with a unique column, and the same request arrives twice. Does the second call fail or succeed?
>
> **A:** At the database it fails, but the API should usually return success.
> - **Database:** the second INSERT is rejected and no row is written. Postgres returns error 23505 (duplicate key) and aborts the whole transaction. In DynamoDB a conditional write fails with `ConditionalCheckFailedException`, while a plain `PutItem` with no condition silently overwrites the item.
> - **API, same request retried** (same idempotency key, same body): return the original success, 201 with the same order ID. The client retried because it never saw the first answer, so an error makes it think the order failed, and the user orders again with a new key.
> - **API, different request on the same key** (a username already taken, or the same idempotency key with a different body): 409 Conflict.
> - **First request still running:** the row exists with status PENDING, so return 409 or 202 ("still processing"), and the client retries later.
>
> Ask the database to skip the duplicate instead of raising an error, then check whether a row was written:
> ```
> INSERT INTO orders (idempotency_key, user_id, amount) VALUES (...)
> ON CONFLICT (idempotency_key) DO NOTHING
> RETURNING order_id;
>
> 1 row    -> first time: 201 + order_id
> 0 rows   -> repeat: SELECT the existing row -> same body: 201 + its order_id, different body: 409
> ```
>
> - `ON CONFLICT DO NOTHING` raises no error, so the transaction is not aborted. The Payments flow in `databases.md` uses the same line.
> - **A unique constraint, not "check first, then insert":** two retries arriving together both find nothing and both insert. The database checks a unique constraint atomically, so exactly one wins.
> - **The unique column must identify the request:** a client-generated idempotency key (created when the user clicks Pay, reused on every retry) or a natural key such as an event ID. An auto-increment ID gives no protection, because each retry gets a new one.
> - **Client-generated ID:** if the client creates the order's UUID, a retry inserts the same primary key, so the primary key is the unique key.

> [!NOTE]
> **Q:** How is each kind of database write made idempotent?
>
> **A:** Through a condition the database checks atomically, inside the same write: a unique key, a `WHERE` on the current state, or a dedupe row in the same transaction.
>
> | Operation                        | Idempotent by itself?          | How to make it safe                           | DynamoDB                                    |
> |----------------------------------|--------------------------------|-----------------------------------------------|---------------------------------------------|
> | INSERT                           | no: a retry adds a second row  | unique request key + `ON CONFLICT DO NOTHING` | conditional put: `attribute_not_exists(pk)` |
> | UPDATE `SET status = 'PAID'`     | mostly                         | guard the state: `WHERE status = 'PENDING'`   | condition `status = PENDING`                |
> | UPDATE `balance = balance + 100` | no: each retry adds again      | dedupe row in the same transaction            | `TransactWriteItems`: dedupe + update       |
> | UPSERT `ON CONFLICT DO UPDATE`   | yes, if values are absolute    | a version check against stale retries         | `PutItem` with a version condition          |
> | DELETE                           | yes: the second deletes 0 rows | return success both times, not 404            | `DeleteItem`                                |
>
> - **Why "mostly" for a value update:** a late retry can undo newer work. `SET status = 'SHIPPED'` times out, the order moves on to DELIVERED, and the retry sets it back to SHIPPED. Allow only valid moves (`WHERE status = 'PACKED'`) or check a version number (`WHERE version = 5`, optimistic locking), and the late retry matches 0 rows.

---

## 10. Network and identity: Virtual Private Cloud and Identity and Access Management ⭐

Two questions are still open: who can even reach the database, and how AWS knows an ECS task may call DynamoDB. The Virtual Private Cloud (VPC) answers the first (the network layer) and IAM the second (the identity layer). A design uses both.

### 10.1 IP addresses, Virtual Private Cloud and subnets: public vs private

A home Wi-Fi network is already a small private subnet behind network address translation (NAT):
```
laptop    192.168.1.5                                     private address, means nothing on the internet
phone     192.168.1.8                                     private address
router    192.168.1.1 inside, 49.36.x.x outside           public address from the internet service provider (ISP)
```

- **The laptop opens google.com:** the router swaps the laptop's private address for its own public one, sends the request out, and passes the reply back. That is NAT, and a NAT gateway (10.2) does the same for a private subnet.
- **Someone on the internet tries to connect to the laptop:** they cannot, because 192.168.1.5 is not an internet address and the router lets no one start a connection in. That is a private subnet.
- A VPC builds the same thing from separate pieces: subnets, route tables and gateways.

**IP address:** a 32-bit number, written as four numbers from 0 to 255, such as `10.0.12.54`.

**Private range:** one of three address ranges reserved for private networks. They never appear on the internet, so every home and every VPC reuses them:
```
10.0.0.0/8        10.x.x.x                       16.7 million addresses   VPCs usually use this
172.16.0.0/12     172.16.x.x - 172.31.x.x        1 million                Docker networks, AWS's default VPC (172.31.x.x)
192.168.0.0/16    192.168.x.x                    65,536                   home routers
```

- **Public addresses are scarce:** 2^32 is about 4.3 billion, fewer than the world's devices, and the free pool ran out in 2011. NAT stretches it: a home, office or VPC shares one public IP, and ISPs share one across many customers (carrier-grade NAT). IPv6, with 128-bit addresses, is the long-term fix. AWS charges for each public IPv4 address, about $3.65 a month.
- **Public addresses never clash,** because each block is handed out to exactly one owner, through regional registries, ISPs and clouds such as AWS.
- **Private addresses clash freely** (millions of homes have a 192.168.1.5), which is harmless because they never leave their network. It matters only when two private networks are joined: two VPCs both on `10.0.0.0/16` cannot be connected, so each VPC gets its own range.

**Classless inter-domain routing (CIDR):** the way a range of addresses is written: `10.0.0.0/16` means the first 16 bits are fixed and the rest vary. Each of the four numbers is 8 bits, and a smaller number after the slash means a bigger range:
```
10.0.0.0/16    first 2 numbers fixed -> 10.0.x.x      2^16 = 65,536 addresses
10.0.1.0/24    first 3 numbers fixed -> 10.0.1.x      2^8  = 256 addresses
0.0.0.0/0      nothing fixed         -> any address
```

**VPC:** your own isolated network in one region, with a private IP range you choose, such as `10.0.0.0/16` (65,536 addresses). Nothing outside can reach anything inside unless you open a path. One VPC spans all the AZs of its region.

**Subnet:** a slice of the VPC's range in exactly one AZ, such as `10.0.1.0/24` (256 addresses) in AZ-a. Spreading a service across AZs means placing it in subnets in each AZ:
```
VPC          10.0.0.0/16     10.0.x.x     the whole range
public-a     10.0.1.0/24     10.0.1.x     AZ-a     ALB, NAT
private-a    10.0.11.0/24    10.0.11.x    AZ-a     ECS tasks
private-b    10.0.12.0/24    10.0.12.x    AZ-b     ECS tasks
db-a         10.0.21.0/24    10.0.21.x    AZ-a     RDS primary
```

- An address tells where something lives: `10.0.12.54` is in private-b, so in AZ-b.
- AWS reserves 5 addresses in every subnet, so a `/24` has 251 usable. A subnet cannot be resized after it is created.
- Every Fargate task takes one address from its subnet, so a full subnet stops new tasks from starting: three `/24`s hold about 700 tasks. Size private subnets for peak tasks per AZ, with room for an AZ failure and for deploys, which briefly double the tasks: a `/20` (4,096) per AZ is comfortable.

**Route table:** each subnet's list of "destination range → where to send it". For each packet, the most specific matching entry wins:
```
public subnet:                          private subnet:
10.0.0.0/16  -> local                   10.0.0.0/16  -> local
0.0.0.0/0    -> internet gateway        0.0.0.0/0    -> NAT gateway in this AZ
```

- **`local`:** every route table has it, for the VPC's whole range, so every subnet reaches every other. Security groups (10.3) narrow that down.
- **`0.0.0.0/0` is the default route,** not the internet's address: it matches any address, and is used only when nothing more specific matches. VPC addresses match `local` first, so what is left for it is traffic leaving the VPC.

A subnet is public or private because of that one line, not a setting on the subnet:
- **Public subnet:** `0.0.0.0/0` goes to an **internet gateway**, the VPC's door to the internet. Resources here can have public addresses.
- **Private subnet:** `0.0.0.0/0` goes to a NAT gateway (10.2). It can call out, and nothing on the internet can start a connection in.
- **Isolated subnet:** no `0.0.0.0/0` line at all, so only the VPC reaches it. Databases often go here.

The standard layout keeps only the ALB public, with one subnet per AZ for each tier:
```
                              Internet
                                 |
                         internet gateway
  VPC 10.0.0.0/16                |
  +----------- AZ-a ------------+----------- AZ-b ------------+
  | public:   ALB node, NAT GW  | public:   ALB node, NAT GW  |
  | private:  ECS tasks         | private:  ECS tasks         |
  | private:  RDS primary       | private:  RDS standby       |
  +-----------------------------+-----------------------------+
```

- **ALB:** needs subnets in at least 2 AZs.
- **RDS:** takes a DB subnet group covering at least 2 AZs, for the primary and the Multi-AZ standby.
- **ECS service:** lists private subnets in each AZ, and spreads its tasks across them.

### 10.2 Outgoing calls: network address translation gateway and Virtual Private Cloud endpoints

Private tasks still call out: to Stripe on the internet, to ECR for images, and to AWS APIs such as DynamoDB, S3 and SQS, which are public AWS services, not inside your VPC.

**NAT gateway:** sits in a public subnet and lets private resources start connections out, while nothing outside can start one in.
- It lives in **one AZ**, so production runs one per AZ, and each AZ's private subnets route to their own NAT. With a single NAT, losing its AZ cuts every private subnet's outgoing calls, and new tasks cannot even pull their image, so the whole multi-AZ design depends on that one AZ.
- It is billed per hour (about $33 a month each in us-east-1) and per GB passing through it, which surprises teams that move a lot of data.

**VPC endpoint:** a private path from the VPC to an AWS service, so the traffic skips the NAT and the internet.
- **Gateway endpoint:** for S3 and DynamoDB only. Free, and not tied to one AZ, so always add them.
- **Interface endpoint (PrivateLink):** for most other services, such as ECR, SQS, CloudWatch Logs and Secrets Manager. Billed per hour in each AZ (about $7 a month per AZ) and per GB. Endpoints for ECR, Secrets Manager and CloudWatch Logs let tasks start and log without a NAT.

**Lambda in a VPC:** by default a Lambda runs outside your VPC. It reaches the internet and AWS APIs, but not an RDS in a private subnet. Attached to private subnets, it reaches RDS (through RDS Proxy, 6.2), and then needs a NAT or endpoints like a task does. Attaching no longer slows cold starts much.

### 10.3 Security groups: which resource may talk to which

**Security group:** a firewall on each resource, such as an ALB, a task or an RDS instance. It holds allow rules only, and everything else is blocked. It is stateful: the reply to an allowed request is allowed back automatically.

A rule can name another security group instead of an IP range, which chains the tiers:
```
alb-sg:  allow 443   from 0.0.0.0/0     (anyone on the internet, HTTPS only)
app-sg:  allow 8080  from alb-sg        (only the ALB reaches the tasks)
db-sg:   allow 5432  from app-sg        (only the tasks reach Postgres)
```

- Tasks get new IP addresses all the time, and the rules still hold, because they name groups, not addresses.
- **Network access control list (ACL):** an optional second firewall per subnet. It is stateless (replies need their own rule) and can deny, such as an IP range. Security groups do most of the work.

### 10.4 Identity and Access Management: roles, policies and Amazon Resource Names

S3, DynamoDB and SQS are not in your VPC, so the network alone cannot protect them. IAM checks every AWS API call: who is calling, and whether a policy allows that action on that resource.

IAM controls what your services and engineers may do in AWS, not your app's users. Customers log in with your own JWTs (`TLS_JWT_Security.md`), or with **Cognito**, AWS's sign-up and login service, which issues JWTs.

**Policy:** a JSON document listing which actions are allowed on which resources, optionally with conditions:
```json
{
  "Effect": "Allow",
  "Action": ["dynamodb:PutItem", "dynamodb:GetItem"],
  "Resource": "arn:aws:dynamodb:us-east-1:123456789012:table/orders"
}
```

- **Least privilege:** grant only what the service needs: `PutItem` and `GetItem` on the `orders` table, not `dynamodb:*` on everything. A compromised service then reaches only that table.
- **Evaluation:** everything is denied by default, an `Allow` opens it, and an explicit `Deny` beats any `Allow`.

**Amazon Resource Name (ARN):** the unique name of any AWS resource, like a URL for it. It is used wherever one part of AWS points at another: a policy's `Resource`, the queue in an SNS subscription, an EventBridge target, the role in a task definition. Format:
```
arn : partition : service : region : account-id : resource
arn : aws       : dynamodb: us-east-1 : 123456789012 : table/orders
```

- **Partition:** almost always `aws`; China and US government regions are `aws-cn` and `aws-us-gov`.
- **Region and account ID:** where the resource lives and who owns it, so a policy can tell your `orders` table from another account's, and grant cross-account access. An empty field (`::`) means it does not apply.
- **Resource:** the type and name, in a format each service defines.

Examples from the order system:
```
DynamoDB table:  arn:aws:dynamodb:us-east-1:123456789012:table/orders
SQS queue:       arn:aws:sqs:us-east-1:123456789012:payment-queue
SNS topic:       arn:aws:sns:us-east-1:123456789012:OrderPlaced
Lambda:          arn:aws:lambda:us-east-1:123456789012:function:send-email
IAM role:        arn:aws:iam::123456789012:role/order-service-task-role     (no region: IAM is global)
S3 bucket:       arn:aws:s3:::reports-bucket                                (no region or account: bucket names are globally unique)
S3 objects:      arn:aws:s3:::reports-bucket/2026/*                         (* = every object under 2026/)
```

> [!WARNING]
> **Trap:** a bucket and its objects have different ARNs. `s3:ListBucket` applies to `arn:aws:s3:::reports-bucket` and `s3:GetObject` to `arn:aws:s3:::reports-bucket/*`, so a policy that lists only one gets "Access Denied" on the other call.

**Role:** an identity with permissions but no password and no permanent keys. A service assumes the role and receives temporary credentials that expire, typically after an hour, and are refreshed automatically. Never put access keys in code or environment variables: a leaked temporary credential soon stops working, while a leaked permanent key works until someone notices.

Roles in what we already use:
- **ECS task role:** what your code may call, such as S3, DynamoDB or SQS. The SDK in the container picks up its credentials by itself.
- **ECS execution role:** what ECS needs to start the task: pull the image from ECR, send logs, read secrets. Mixing up the two roles is a common mistake.
- **Lambda execution role:** what the function may call, like a task role.
- **Pre-signed S3 URLs** (`databases.md`): signed with the backend's role, so a URL carries only that role's permissions.

**Resource-based policy:** a policy on the resource itself, saying who may use it:
- an **S3 bucket policy,** such as "only the reports service's role", or "only through our VPC endpoint";
- an **SQS queue policy** or **SNS topic policy:** how SNS gets permission to write into the queues of 9.1;
- a **Lambda resource policy:** who may invoke the function, such as API Gateway or EventBridge.

**Secrets Manager:** stores database passwords and API keys, such as Stripe's, and can rotate them. The execution role reads them when the task starts, so they never sit in the code or the image.

### 10.5 How the network and identity layers fit together

| Question                                  | Layer    | Tool                                             |
|-------------------------------------------|----------|--------------------------------------------------|
| Can the internet reach this at all?       | network  | public vs private subnet                         |
| Which resource may connect to which?      | network  | security groups chained by group                 |
| Can private resources call out?           | network  | NAT gateway per AZ, VPC endpoints                |
| May this service call this AWS API?       | identity | IAM role with a least-privilege policy           |
| Who may use this bucket, queue, function? | identity | resource-based policy                            |
| Where do passwords and API keys live?     | identity | Secrets Manager, read through the execution role |

---

## 11. Search: Amazon OpenSearch Service

- **What:** AWS's managed OpenSearch, the fork of Elasticsearch 7.10 (section 1 of `ElasticSearch.md`). AWS runs the cluster and its patching and backups. I create an index and send JSON documents.
- **A secondary store:** the database stays the source of truth, and a change feed (CDC, then a queue or Kafka, then an indexer) fills the search index, so it is eventually consistent (section 8 of `ElasticSearch.md`).
- **Used for:** full-text search, filters and facets, log analytics, and vector search through its k-NN feature.
- **For RAG:** it is option B in section 9.4 of `AI_Integration.md`, with keyword and vector search in one engine.
- **Where it sits:** like a database, in private subnets behind security groups (section 10).
- **Vs the other stores:** DynamoDB cannot search inside text, and RDS Postgres full-text search is enough for a small feature. Use OpenSearch when search is a main feature.

---

## 12. Related notes

- [`AWS-local.md`](../AWS-local.md): roadmap for practising these services on localhost with one project
- [`AWS_SQS.md`](AWS_SQS.md): SQS lifecycle, visibility timeout, first-in-first-out (FIFO) queues, DLQ, idempotency
- [`databases.md`](databases.md): DynamoDB, S3, replication lag, sharding
- [`Cassandra.md`](Cassandra.md): partition and sort keys, consistent hashing, Cassandra vs DynamoDB
- [`Kafka.md`](Kafka.md): partitions, consumer groups, delivery guarantees, SNS + SQS fan-out
- [`networking.md`](networking.md): load balancers and API gateway
- [`TLS_JWT_Security.md`](TLS_JWT_Security.md): user login and JWTs, the layer IAM does not cover
- [`ElasticSearch.md`](ElasticSearch.md): inverted index, relevance, vector search, keeping search in sync
