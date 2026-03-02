# 🐳 Docker Essentials — Go-To Command Reference

A practical guide covering the most common Docker tasks with step-by-step instructions.

---

## 1. Is Docker Running on This Server?

**Question:** How do I check if the Docker daemon is active before running any commands?

```bash
sudo systemctl status docker
```

**What to look for:** The output should show `Active: active (running)`. If it shows `inactive` or `failed`, start Docker first:

```bash
sudo systemctl start docker
```

---

## 2. How Do I Deploy a New Container?

**Question:** How do I create and run a new container from an image?

**Syntax:**
```bash
docker run -d --name <container_name> <image>:<tag>
```

**Example — Deploy an nginx container using the alpine tag:**
```bash
docker run -d --name nginx_3 nginx:alpine
```

**Flags explained:**
| Flag | Meaning |
|------|---------|
| `-d` | Detached mode — runs the container in the background |
| `--name` | Assigns a custom name to the container |
| `nginx` | The image name |
| `alpine` | The image tag (lightweight version) |

---

## 3. How Do I See What Containers Are Running?

**Question:** How do I list all currently running containers?

```bash
sudo docker ps
```

**To see ALL containers (including stopped ones):**
```bash
sudo docker ps -a
```

---

## 4. How Do I Stop and Start a Container?

**Question:** How do I stop a running container without deleting it, and start it again later?

**Stop a container:**
```bash
sudo docker stop <container_name>
```

**Start a stopped container:**
```bash
sudo docker start <container_name>
```

**Example:**
```bash
sudo docker stop nginx_3
sudo docker start nginx_3
```

---

## 5. How Do I Delete a Container on a Remote Server?

**Question:** The container is running on a remote server — how do I SSH in and remove it?

**Step 1 — SSH into the server:**
```bash
ssh <username>@<public_IP>
```

**Step 2 — Check what containers are running:**
```bash
docker ps
```

**Step 3 — Stop the running container:**
```bash
docker stop <container_name>
```

**Step 4 — Delete the container:**
```bash
docker rm <container_name>
```

**Example (full flow):**
```bash
ssh admin@203.0.113.45
docker ps
docker stop nginx_3
docker rm nginx_3
```

> ⚠️ A container must be **stopped** before it can be removed. You can force-remove a running container with `docker rm -f <container_name>`.

---

## 6. How Do I Copy a File Into a Running Container?

**Question:** How do I transfer a file from my host server into a Docker container?

**Syntax:**
```bash
docker cp <source_path> <container_name>:<destination_path>
```

**Example — Copy a config file into nginx_3:**
```bash
docker cp ./nginx.conf nginx_3:/etc/nginx/nginx.conf
```

**To copy a file OUT of a container:**
```bash
docker cp <container_name>:<source_path> <destination_path>
```

---

## 7. How Do I Mount a Host Folder Into a Container?

**Question:** How do I link a folder on the host machine to a folder inside the container (volume mapping)?

**Syntax:**
```bash
docker run -d --name <container_name> -v <host_path>:<container_path> <image>:<tag>
```

**Example:**
```bash
docker run -d --name nginx_3 -v /home/admin/webfiles:/usr/share/nginx/html nginx:alpine
```

**To inspect existing volume mounts on a running container:**
```bash
docker inspect <container_name> --format='{{range .Mounts}}{{.Source}} -> {{.Destination}}{{end}}'
```

**Example:**
```bash
docker inspect <container_name> --format='{{range .Mounts}}{{.Source}} -> {{.Destination}}{{end}}'
```

---

## 8. How Do I Check If a Website Is Accessible on a Host Port?

**Question:** My container is running — how do I verify the website or API is reachable on a specific port?

**Step 1 — Run the container with port mapping:**
```bash
docker run -d --name nginx_3 -p 8080:80 nginx:alpine
```
> This maps **host port 8080** → **container port 80**

**Step 2 — Test with curl:**
```bash
curl http://localhost:8080
```

**What to expect:** If successful, you'll see the HTML of the nginx welcome page returned in your terminal.

---

## 9. Quick Reference Cheat Sheet

| Task | Command |
|------|---------|
| Check Docker status | `sudo systemctl status docker` |
| Run a new container | `docker run -d --name <name> <image>:<tag>` |
| List running containers | `sudo docker ps` |
| List all containers | `sudo docker ps -a` |
| Stop a container | `sudo docker stop <name>` |
| Start a container | `sudo docker start <name>` |
| Remove a container | `docker rm <name>` |
| Force remove (running) | `docker rm -f <name>` |
| Copy file to container | `docker cp <src> <container>:<dest>` |
| Inspect volume mounts | `docker inspect <name> --format='{{range .Mounts}}{{.Source}} -> {{.Destination}}{{end}}'` |
| Test port with curl | `curl http://localhost:<port>` |

---

*Last updated: March 2026*
