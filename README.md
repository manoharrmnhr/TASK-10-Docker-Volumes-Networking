# TASK 10: Docker Volumes & Networking

## 📌 Objective
The goal of this task is to understand **Docker data persistence and container networking** by performing hands-on experiments with Docker volumes and custom networks.

This task demonstrates:
- Why containers lose data
- How Docker volumes solve the data loss problem
- How containers communicate using Docker networks
- How real-world applications persist data and interact internally

---

## 🧠 Problem Statement: Data Loss in Containers

Docker containers are **ephemeral by nature**. Any data written inside a container filesystem is lost once the container is removed.

This becomes a major issue for:
- Databases
- Application logs
- User-uploaded files

To solve this problem, Docker provides **Volumes**, which store data outside the container lifecycle.

---

## 🛠 Tools Used

- Docker (Primary)
- BusyBox (Lightweight container for testing)
- Nginx (For networking demonstration)

---

## 📂 GitHub Repository Structure

```
TASK-10-Docker-Volumes-Networking/
.
├── architecture-diagram.png
├── README.md
└── screenshots
    ├── 01-container-data-loss.png
    ├── 02-volume-created.png
    ├── 03-volume-attached.png
    ├── 04-data-written.png
    ├── 05-data-persisted.png
    ├── 06-network-created.png
    ├── 07-Connect Multiple Containers to Network.png
    ├── 08-container-communication.png
    ├── 09-network-inspect.png
    └── 10-volume-after-container-removal.png
```

---

## 🚀 Step-by-Step Implementation

---

## 1️⃣ Demonstrating Data Loss in Containers

### Run a container without volume

```bash
docker run -it --name test-container busybox sh
```

Inside the container:
```sh
echo "Important Data" > /tmp/data.txt
exit
```

Remove the container:
```bash
docker rm test-container
```

🔴 Result: Data is permanently lost.

📸 Screenshot: `01-container-data-loss.png`

---

## 2️⃣ Create Docker Volume Using CLI

```bash
docker volume create app_volume
```

Verify volume creation:
```bash
docker volume ls
```

📸 Screenshot: `02-volume-created.png`

---

## 3️⃣ Attach Volume to a Container

```bash
docker run -it \
  --name volume-container \
  -v app_volume:/data \
  busybox sh
```

📸 Screenshot: `03-volume-attached.png`

---

## 4️⃣ Store Data Inside Mounted Volume

Inside the container:
```sh
echo "Persistent Docker Data" > /data/info.txt
cat /data/info.txt
exit
```

📸 Screenshot: `04-data-written.png`

---

## 5️⃣ Verify Data Persistence After Container Removal

Remove the container:
```bash
docker rm volume-container
```

Run a new container using the same volume:
```bash
docker run -it \
  --name volume-container-2 \
  -v app_volume:/data \
  busybox sh
```

Verify data:
```sh
cat /data/info.txt
```

✅ Data persists successfully.

📸 Screenshot: `05-data-persisted.png`

---

## 6️⃣ Create Custom Docker Network

```bash
docker network create app-network
```

Verify network:
```bash
docker network ls
```

📸 Screenshot: `06-network-created.png`

---

## 7️⃣ Connect Multiple Containers to Network

### Backend Container
```bash
docker run -d \
  --name backend \
  --network app-network \
  --network-alias api \
  nginx
```

### Frontend Container
```bash
docker run -it \
  --name frontend \
  --network app-network \
  busybox sh
```

📸 Screenshot: `09-volume-after-container-removal.png`

---

## 8️⃣ Test Container-to-Container Communication

Inside the frontend container:
```sh
ping api
```

or
```sh
wget -qO- http://api
```

✅ Containers communicate using network aliases.

📸 Screenshot: `08-container-communication.png`

---

## 9️⃣ Inspect Volumes and Networks

Inspect volume:
```bash
docker volume inspect app_volume
```

Inspect network:
```bash
docker network inspect app-network
```

📸 Screenshot: `07-network-inspect.png`

---

## 🔟 Remove Containers and Confirm Volume Persistence

```bash
docker rm -f backend frontend volume-container-2
docker volume ls
```

✔ Volume still exists
✔ Data remains intact

📸 Screenshot: `10-volume-after-container-removal.png`

---

## 🧩 Architecture Diagram

```
+-------------+        Docker Network        +-------------+
|  Frontend   | <------------------------> |   Backend   |
|  Container  |         app-network         |  Container  |
+-------------+                               +-------------+
                                                     |
                                                     |
                                              +-------------+
                                              | Docker      |
                                              | Volume      |
                                              | app_volume  |
                                              +-------------+
```

📸 File: `architecture-diagram.png`

---

## 🎯 Final Outcome

After completing this task, we have:
- Understood why containers lose data
- Implemented Docker volumes for persistent storage
- Verified data persistence across container lifecycle
- Created custom Docker networks
- Enabled container-to-container communication using network aliases

This task demonstrates **production-grade understanding of Docker storage and networking fundamentals**.

---

## 🧠 Interview Summary

> Docker containers are stateless by default. Docker volumes persist data beyond container lifecycle, and Docker networks enable service discovery and secure container communication using network aliases.

