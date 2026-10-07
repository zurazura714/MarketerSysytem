# 🐳 Docker Learning Guide v2 — MarketerSystem

*From "it works on my machine" to "it works on every machine."*

> **What this is:** your personal, hands-on Docker course, built around YOUR project.
> **v2 (2026-10-08)** is a full rewrite of v1. It adds deeper explanations, the *why* behind every step, pictures,
> interview questions and real traps found in your own code. v1 stays in `CLAUDE-docker-learning.md`
> for history only. Started 2026-07-07. This file is committed to the repo on purpose (learning in public).
>
> **Progress tracking:** tick `- [x]` yourself and add a row to the Session log at the bottom. Or tell
> any Claude session **"docker learning, I finished X"** and it will tick the boxes, log the date and
> commit for you. If you say only **"docker learning"**, Claude resumes at your first unchecked box.

## Contents

**Part 1 — Orientation**
1. Where you are now (+ a warm-up for coming back after a break)
2. Why are we doing this? The big picture
3. How to use this guide, and why these rules work
4. Docker in pictures (the mental model)
5. The debugging loop (the doctor's method)

**Part 2 — The stages**
- Stage 0 — Containers by hand ✅
- Stage 1 — Volumes: watch data die, then survive ✅
- Stage 2 — Your first Dockerfile ✅
- Stage 3 — Multi-stage + chiseled: ship the meal, not the kitchen 🟡 **← you are here**
- Stage 4 — Docker Compose: the real deliverable
- Stage 5 — Break & fix drills
- 🎓 Graduation

**Part 3 — Reference**
- 🏛️ Your Bug Museum
- ⌨️ Command cheat sheet
- 🔭 What comes next (Month 2 preview)
- 🔑 Answer key (spoilers!)
- 📓 Session log

---

# Part 1 — Orientation

## 1. Where you are now

```
  Stage 0  Containers by hand       DONE  2026-07-14
  Stage 1  Volumes                  DONE  2026-07-14
  Stage 2  Your first Dockerfile    DONE  2026-07-16  (.dockerignore 2026-08-13)
  Stage 3  Multi-stage + chiseled   >>>>  YOU ARE HERE  (draft written 2026-08-07)
  Stage 4  Docker Compose           ....  the Month-1 deliverable
  Stage 5  Break & fix drills       ....
  Graduation                        ....
```

**Your next step → Stage 3, step 3.2:** build the multi-stage Dockerfile you already wrote, then run it.
Something surprising is waiting for you there. It's a *real* bug, not a planted one. 🕵️

**Facts about your setup**
- You work on more than one PC. **Git carries your files** (Dockerfile, .dockerignore, this guide), **but not your Docker state.** Images, containers and volumes exist only on the machine where you created them. On a different PC you start with an empty Docker, and the first pulls take time again.
- Files that exist now: `Dockerfile` (two stages: SDK build → chiseled runtime) and `.dockerignore`.
- On 2026-10-08 Docker Desktop was not running on PC 1, so every `docker` command failed with `failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine`. That message only means "start Docker Desktop first" (Bug Museum #9).

### Coming back after a break? 10-minute warm-up

1. Start **Docker Desktop** and wait until it says the engine is running.
2. Run `docker version`. You should see a **Client** section *and* a **Server** section. If the Server section is missing, the engine isn't running yet.
3. Take inventory of *this* machine. 🔮 Predict first: what is still here from last time?
   ```
   docker ps -a
   docker image ls
   docker volume ls
   ```
4. Read the 🏛️ Bug Museum (Part 3). It takes 3 minutes and brings back lessons you already paid for.
5. Look at the pictures in section 4 once more.
6. Continue at the first unchecked box.

---

## 2. Why are we doing this? The big picture

### The problem: "it works on my machine"

To run MarketerSystem today, a person needs:
- **Windows** (LocalDB only exists on Windows)
- the **.NET 10 SDK**
- **SQL Server LocalDB** installed
- a new enough **Visual Studio**, or the build fails

You already lived this problem. Your Visual Studio 2022 (17.8) refused to build the project with
`NETSDK1045: The current .NET SDK does not support targeting .NET 10.0`. Same code, different machine, broken.
Now imagine a recruiter or a tech lead trying to run your portfolio project. They give up after 5 minutes.

### The solution: ship the machine together with the code

Docker packs your app **and everything it needs to run** (the right .NET runtime, the right operating-system
libraries, the configuration) into one **image**. Anyone with Docker can run that image on Windows, Mac,
Linux or a cloud server, and get exactly the same result.

After Month 1, running your project will look like this:
```
git clone <your-repo-url>
cd MarketerSysytem
copy .env.example .env        # then put a password into .env
docker compose up --build
```
SQL Server starts, the API starts, the database is created, migrations run, and seed data is inserted.
No Visual Studio. No LocalDB. Not even the .NET SDK.

### 💡 Fun fact: why is it called "Docker"?

A *docker* is a dock worker: someone who loads and unloads ships. Before 1956, ships were loaded sack by sack
and box by box. It was slow and expensive, and cargo got lost or broken. Then the **standard shipping container**
arrived: one box with a standard size that every ship, train, truck and crane in the world could handle, no
matter what was inside. World trade exploded. Docker copies that idea for software: one standard "box" that
every laptop, server and cloud can run the same way, whether it holds .NET, Java or Python.

### Why it matters for YOU: the roadmap

```
  Month 1   Docker            <- you are here: package the app as an image
  Month 2   Azure             the SAME image runs in Azure App Service
  Month 3   Redis + RabbitMQ  more containers next to yours (cache, message broker)
  Month 4+  Microservices     many images, one per service, plus observability
```
Every later month builds on this one. Docker is also expected knowledge for senior .NET roles.
That's why every stage ends with a 🎤 **Interview corner** of questions that interviewers really ask.

---

## 3. How to use this guide, and why these rules work

| Rule | Why it works |
|---|---|
| **1. Predict before you run.** Before every command, say or write what you expect. | Your brain learns most from **surprise**: the gap between what you expected and what happened. If you don't predict, you can't be surprised, and you remember much less. |
| **2. Type commands, don't paste them.** | Typing makes you read every character (`-p 1433:1433`: which side is the host?). It also builds muscle memory for interviews and live debugging. |
| **3. Draft every file yourself first.** Then compare it with the answer key: `docs/superpowers/specs/2026-06-11-docker-design.md`. | Reading a Dockerfile feels easy. *Writing* one shows you exactly what you don't know yet. The answer key is for *after* your attempt. |
| **4. Break things on purpose.** | At work you'll spend more time fixing containers than writing them. Practicing failure in a safe place gives you a calm, repeatable method for real incidents. |
| **5. Explain it out loud.** | If you can't explain it simply, you don't understand it yet. The Interview corners make you practice exactly this. |
| **6. One stage per sitting is enough.** | 30–60 focused minutes beat a 4-hour marathon. Stop at a ✅ and come back fresh. |

### Icons used in this guide

| Icon | Meaning |
|---|---|
| 🎯 | **Mission**: what this stage achieves, and why |
| 🧠 | **Concept**: the idea, explained *before* you use it |
| 🔮 | **Predict**: make a guess before you press Enter! |
| 👀 | **Expect**: what you should see |
| 💡 | **Why it matters** |
| ⚠️ | **Trap**: a common mistake |
| 💥 | **Break it**: a controlled failure for you to diagnose |
| 🤔 | **Think**: a question whose answer is in the Answer key |
| 🏢 | **At work**: how real teams use this |
| 🎤 | **Interview corner**: answer out loud; the answers are in the Answer key |
| 🏆 | **Achievement**: what you can do now |

---

## 4. Docker in pictures (the mental model)

### 4.1 The vocabulary, mapped to things you already know

| Docker word | .NET analogy | Everyday analogy |
|---|---|---|
| **Image** | a **class**: a template | a frozen meal: recipe + ingredients, ready to heat |
| **Container** | an **object** (`new`): one instance of the class | that meal, heated up and being eaten |
| **Dockerfile** | your build script | the recipe card |
| **Layer** | a git commit: one change on top of the previous one | transparent sheets stacked on top of each other |
| **Registry** (Docker Hub, `mcr.microsoft.com`) | NuGet.org | an app store |
| **Tag** (`:10.0`, `:2022-latest`) | a package version | the edition of a book |
| **Volume** | a database file that lives outside your app | a USB drive you can plug into any laptop |
| **Port mapping** (`-p 8080:8080`) | (no analogy) | a hotel reception that forwards calls to room numbers |
| **Network** | (no analogy) | an office network where computers call each other by name |
| **Compose file** | a `.sln` file: several projects that belong together | a party plan: who comes, and in what order |
| **ENTRYPOINT** | `Main()` | the one job the container exists to do |

You found the most important one yourself in Stage 0: **image = class, container = instance.**
One class gives many objects. One image gives many containers.

### 4.2 The golden rule: a container lives exactly as long as its main process

A container is **not** a small computer that stays switched on. It is **a process in a box.**
When the main process (the ENTRYPOINT) ends, the container stops, just like a console app ends when `Main()` returns.

- `hello-world` prints a message and its process ends → `Exited (0)` one second later.
- SQL Server and your Web API never "finish" (they wait for requests forever) → the container keeps running.

### 4.3 Containers are not virtual machines

```
        VIRTUAL MACHINES                           CONTAINERS

  +-----------+  +-----------+            +-----------+  +-----------+
  |   App A   |  |   App B   |            |   App A   |  |   App B   |
  |   libs    |  |   libs    |            |   libs    |  |   libs    |
  | Guest OS  |  | Guest OS  |            +-----------+  +-----------+
  | (kernel!) |  | (kernel!) |            |     container engine     |
  +-----------+  +-----------+            +--------------------------+
  |        hypervisor        |            | ONE shared Linux kernel  |
  +--------------------------+            +--------------------------+
  |         hardware         |            |         hardware         |
  +--------------------------+            +--------------------------+
   boots in minutes, GBs each              starts in seconds, MBs each
```

A **virtual machine** pretends to be a whole computer, with its own operating-system kernel.
A **container** is a normal process that the kernel *isolates*. It gets its own view of the filesystem, its own
network and its own process list, but it **shares the kernel** with every other container. That's why
containers start in seconds and weigh MBs, while VMs boot in minutes and weigh GBs.
(Interviewers love this question.)

### 4.4 Where Docker really runs on your Windows PC

```
  YOUR WINDOWS PC
   |
   +-- PowerShell: "docker ..."       only a CLIENT: it sends requests
   |        |
   |        v
   +-- Docker Desktop = a hidden Linux VM (WSL2)
   |     |
   |     +-- Docker Engine            does the real work
   |           +-- images             read-only templates
   |           +-- containers         isolated Linux processes
   |           +-- volumes            data that outlives containers
   |
   +-- SSMS / browser --> localhost:1433 / localhost:8080 --> forwarded into a container
```

Containers are **Linux** processes, so they need a Linux kernel. On Windows, Docker Desktop runs a small,
hidden Linux virtual machine (using WSL2), and the Docker Engine lives inside it. The `docker` command in
PowerShell is only a **client**: it sends requests to that engine.

This one picture explains many things you'll meet:
- **`failed to connect to the docker API at npipe:...`**: Docker Desktop isn't running, so the client can't find the engine.
- **Images are Linux images** (Ubuntu, Debian…), even on your Windows PC.
- **LocalDB can never work in a container.** LocalDB is a Windows program, and inside a container there is no Windows.
- **Volume paths look like `/var/lib/docker/volumes/...`** because volumes live inside the hidden Linux VM, not in a normal folder on `C:`.
- **The build context is uploaded** to the engine when you build (Stage 2).

### 4.5 The life of a container

```
  [ image ]
      |
      |  docker run   (= pull if missing + create + start)
      v
  [ container: RUNNING ]
      |
      |  the main process ends  -- or --  docker stop
      v
  [ container: EXITED ]      still exists: its logs and files are kept
      |
      +-- docker start   -->  RUNNING again (same box, same files)
      |
      +-- docker rm      -->  GONE (its writable layer is deleted too)
```

---

## 5. The debugging loop (the doctor's method)

A good doctor doesn't start with surgery. First they look at the patient. Then they ask what happened. Then
they read the medical chart. Only then do they operate. Debugging containers works the same way:
**cheap and safe steps first, invasive steps last.**

| Step | Command | The doctor asks | What you learn |
|---|---|---|---|
| 1 | `docker ps -a` | Is the patient alive? | Running or exited? Which exit code? When did it stop? |
| 2 | `docker logs <name>` | What happened? | The app's own words: errors, stack traces, "ready" messages |
| 3 | `docker inspect <name>` | What does the chart say? | The real configuration: env vars, ports, volumes, exit code, health |
| 4 | `docker exec -it <name> bash` | Surgery: look inside | Files, processes, network, seen from inside the box |

Good to know:
- `docker logs` also works on **stopped** containers. Logs are kept until the container is removed.
  ⚠️ That's why `--rm` is dangerous while debugging: it deletes a crashed container *and its logs* immediately.
- Step 4 only works if the container is **running** *and* its image **contains a shell**. It fails on
  `hello-world` and on chiseled images (Stage 3), because they ship no shell at all.
- Useful `inspect` shortcuts (they work in PowerShell exactly as written):
  ```
  docker inspect --format "{{.State.ExitCode}}" <name>
  docker inspect --format "{{json .State.Health}}" <name>
  docker inspect --format "{{json .Config.Env}}" <name>
  ```

### Exit code decoder

| Exit code | Meaning | Where you meet it |
|---|---|---|
| `0` | Finished normally | `hello-world` |
| `1` | The app hit an error and quit | SQL Server with a weak password |
| `134` | Aborted (128 + signal 6) | a .NET app that stops itself on purpose (`FailFast`) or crashes hard |
| `137` | Killed (128 + signal 9) | `docker rm -f`, `docker kill`, or out of memory |
| `143` | Asked to stop (128 + signal 15) | `docker stop` (many apps catch the signal and exit with `0` instead) |

Rule of thumb: **an exit code of 128 + N means "stopped by signal N".**

---

# Part 2 — The stages

## Stage 0 — Containers by hand

**Status:** ✅ Complete (2026-07-14)

### 🎯 Mission
Run other people's images by hand until you *feel* the difference between an image and a container, and
understand ports and environment variables. No files yet, only commands.

### 🧠 Concept: what `docker run` really does
`docker run` is three commands in one:
1. **pull**: download the image if it isn't on your machine yet (you watched the layers download)
2. **create**: make a new container (the box) from the image
3. **start**: run the image's main process inside the box

⚠️ That's why `docker run` **always creates a NEW container**. To restart an existing stopped container, use
`docker start <name>`. Never `run` it again. (You learned this the hard way: Bug Museum #4.)

### Steps

- [x] **0.1 — Hello world.** `docker run hello-world` *(done 2026-07-08)*
  - 🔮 The image isn't on your PC. What will Docker do?
  - 👀 `Unable to find image 'hello-world:latest' locally` → the download → "Hello from Docker!" → back at your prompt.
  - 💡 The container exited right after printing, because its main process finished (golden rule 4.2).
    Fun fact: the hello-world image is only a few kilobytes. It's built `FROM scratch` (a completely empty image) plus one tiny program.

- [x] **0.2 — Running vs. all.** `docker ps` vs. `docker ps -a` *(done 2026-07-08)*
  - 👀 `docker ps` shows only **running** containers. It was empty, because hello-world had already exited.
    `docker ps -a` shows **all** containers, including stopped ones: `Exited (0) ... wonderful_bhabha`.
  - 💡 A stopped container still exists, with its logs and its files, until you `docker rm` it.
    When you don't use `--name`, Docker invents a funny name (adjective_scientist).

- [x] **0.3 — Run SQL Server by hand.** *(done 2026-07-13)*
  ```
  docker run --name learn-sql -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=Learn_Sql_2026!" -p 1433:1433 -d mcr.microsoft.com/mssql/server:2022-latest
  ```
  (Any strong password works. Just **don't type angle brackets** unless you want a new museum exhibit. 😉)

  Every flag explained:

  | Flag | What it does | Why you need it |
  |---|---|---|
  | `--name learn-sql` | Gives the container a name you choose | You'll type it in every later command (`logs`, `stop`, `rm`, `exec`) |
  | `-e "ACCEPT_EULA=Y"` | Sets an environment variable inside the container | SQL Server refuses to start until you accept its license |
  | `-e "MSSQL_SA_PASSWORD=..."` | Another environment variable | Sets the password of the `sa` admin login. **Env vars are how containers are configured**: same image, different behavior |
  | `-p 1433:1433` | Publishes a port, as `host:container` | Without it, SQL Server runs, but nothing outside the container can reach it |
  | `-d` | Detached: runs in the background | Gives you your terminal back and prints the new container's ID |
  | `mcr.microsoft.com/mssql/server:2022-latest` | The image to use | registry / repository : tag (Stage 2 explains this address) |

  🧠 The port mapping in a picture:
  ```
     YOUR WINDOWS PC                         CONTAINER "learn-sql"
   +-------------------+                     +------------------------+
   | SSMS connects to  |    -p 1433:1433     | SQL Server listens     |
   | localhost,1433    | ------------------> | on port 1433           |
   +-------------------+   host : container  +------------------------+
  ```
  Every container has **its own private network**, so port 1433 inside one container never collides with
  port 1433 inside another. Only the **host side** can collide. That's why the weak-password drill (0.7)
  used `-p 1434:1433`: host port 1433 was already taken by learn-sql.

- [x] **0.4 — Is it alive?** `docker ps`
  - 👀 STATUS `Up ...` and PORTS like `0.0.0.0:1433->1433/tcp`. It also shows up in Docker Desktop → Containers.
  - 💡 The container appears only *after* the image download finishes. On PC 1 you looked at Docker Desktop
    while the ~1.5 GB download was still running and saw nothing (Bug Museum #6).

- [x] **0.5 — Read the logs.** `docker logs learn-sql`
  - 👀 Look for: `SQL Server is now ready for client connections. This is an informational message; no user action is required.`
  - 💡 `-d` printed an ID immediately, but that only meant "the process started". The logs tell you when it's
    actually *ready*. SQL Server needs about 10–30 seconds. (This exact gap is why Stage 4 needs healthchecks.)
  - Tip: `docker logs -f learn-sql` follows the logs live. Ctrl+C stops following; the container keeps running.

- [x] **0.6 — Connect with SSMS.**
  - Server name: `localhost,1433` (a **comma**, not a colon: that's SQL Server syntax). Authentication: SQL Server Authentication, login `sa`, your password.
  - ⚠️ If SSMS complains about the certificate, tick **"Trust server certificate"**. The container uses a
    self-signed certificate, and newer SSMS versions require encryption by default.
  - Then create something you can lose later (Stage 1 destroys it on purpose):
  ```sql
  CREATE DATABASE LearnDB;
  GO
  USE LearnDB;
  CREATE TABLE Note (Id INT PRIMARY KEY, Text NVARCHAR(100));
  INSERT INTO Note VALUES (1, N'hello from a container');
  ```
  - 💡 SQL Server has run on Linux since SQL Server 2017. You just used a Microsoft database running on
    Ubuntu, inside a Linux VM, on Windows, and SSMS couldn't tell the difference.

- [x] **0.7 — 💥 Break it: a weak password.**
  ```
  docker run --name weak-sql -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=abc" -p 1434:1433 -d mcr.microsoft.com/mssql/server:2022-latest
  ```
  - 🔮 Will `docker run` print an error?
  - 👀 No! It prints a container ID as if everything were fine. A few seconds later, `docker ps` → gone.
    `docker ps -a` → `Exited (1)`. `docker logs weak-sql` → a message that the password doesn't meet SQL Server's password policy.
  - 💡 **The lesson of this stage: "started" is not "healthy".** `docker run -d` only promises that the process
    started. Always check `ps -a` and `logs`. SQL Server's rule: at least 8 characters, from at least 3 of these
    4 groups: uppercase, lowercase, digits, symbols.
  - Clean up: `docker rm weak-sql`

- [x] **0.8 — 🎤 Interview corner** *(Q1–Q3 done 2026-07-14; Q4–Q5 are new in v2, so try them as review)*
  1. What's the difference between an image and a container?
  2. `docker run -d` returned a container ID. Does that mean the app works? How do you check?
  3. Where does `LearnDB`'s data physically live right now?
  4. What's the difference between `docker run` and `docker start`?
  5. Two SQL Server containers both listen on port 1433. Is that a problem? What about the host side?

**In your own words** (session log, 2026-07-14):
> "image = class, container = instance" · "`docker run` always creates a NEW container; to bring back a stopped
> one use `docker start`" · "a returned container ID means started, NOT healthy" · "data in the writable layer
> survives stop/start but dies on `docker rm`"

### 🏆 Achievement unlocked: *Container Wrangler*
You can pull, run, inspect, stop and remove containers, configure them with env vars and publish ports.
And you know that "started" is not "healthy".

---

## Stage 1 — Volumes: watch data die, then survive

**Status:** ✅ Complete (2026-07-14)

### 🎯 Mission
Make data survive the death of a container. You don't just *read* why volumes exist: you *feel* it, by losing a
database on purpose.

### 🧠 Concept: the writable layer is temporary

An image is read-only. When a container starts, Docker puts a thin **writable layer** on top of the image
layers. Every file the container creates or changes goes into that layer, including SQL Server's database files.

The writable layer belongs to that one container. It survives `docker stop` and `docker start`. But when you
`docker rm` the container, **the writable layer is deleted with it.**

A **volume** is storage that lives *outside* the container, with its own life cycle. You "plug it in" at a path
inside the container. When the container dies, the volume stays, and you can plug it into the next container.

```
   WITHOUT a volume                     WITH  -v learn-sql-data:/var/opt/mssql

   +----------------------------+       +----------------------------+
   | writable layer             |       | writable layer             |
   |   LearnDB.mdf  <-- data!   |       |   (nearly empty)           |
   +----------------------------+       +----------------------------+
   | image layers (read-only)   |       | image layers (read-only)   |
   +----------------------------+       +-------------+--------------+
                                                      |
   docker rm  =>  LearnDB is gone                     | /var/opt/mssql is
                                                      | plugged in from:
                                                      v
                                        +----------------------------+
                                        | volume "learn-sql-data"    |
                                        |   LearnDB.mdf / .ldf       |
                                        +----------------------------+
                                        docker rm  =>  volume survives
```

Think of it like this: the container is a laptop you can throw away and replace at any time. The volume is a USB
drive. Plug the drive into the new laptop, and all your files are there.

### Steps

- [x] **1.1 — Watch data die.** Run `docker rm -f learn-sql`, then run the same `docker run` again (no volume) and connect with SSMS.
  - 🔮 Is LearnDB still there?
  - 👀 It's gone. The new container got a fresh writable layer from the image.
  - 💡 `docker rm -f` = kill the process (SIGKILL) + remove the container. Plain `docker rm` refuses to remove
    a running container. That's a safety net.

- [x] **1.2 — Add a volume.** It's one new flag:
  ```
  docker run --name learn-sql -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=Learn_Sql_2026!" -p 1433:1433 -v learn-sql-data:/var/opt/mssql -d mcr.microsoft.com/mssql/server:2022-latest
  ```
  - `-v learn-sql-data:/var/opt/mssql` means "mount the volume named `learn-sql-data` at `/var/opt/mssql` inside
    the container". That folder is where SQL Server on Linux keeps its `.mdf` and `.ldf` files. If the volume
    doesn't exist yet, Docker creates it.
  - Recreate LearnDB → `docker rm -f learn-sql` → run the **same command with the same `-v`** → connect with SSMS.
  - 👀 LearnDB is back. The new container found the old database files on the volume.

- [x] **1.3 — Where is it?** `docker volume ls` and `docker volume inspect learn-sql-data`
  - 👀 The Mountpoint is something like `/var/lib/docker/volumes/learn-sql-data/_data`: a Linux path inside
    Docker Desktop's hidden VM (picture 4.4), not a normal folder on `C:`.

- [x] **1.4 — Clean up.** `docker rm -f learn-sql`, then `docker volume rm learn-sql-data`.
  - 💡 `docker rm` **never** deletes a named volume. You must delete it on purpose with `docker volume rm`.
    That protects your data, but old volumes can quietly fill your disk. Check `docker volume ls` sometimes.

- [x] **1.5 — 🎤 Interview corner** *(Q1–Q2 done 2026-07-14; Q3–Q4 are new in v2)*
  1. When does `docker rm` lose data, and when doesn't it?
  2. What's the difference between the container's filesystem and a volume?
  3. You started a database container *without* `-v`, and the data turned out to be important. The container is still running. What can you do? 🤔
  4. What's the difference between a named volume and a bind mount?

### 🧠 Bonus concept: named volume vs. bind mount

| | Named volume: `-v learn-sql-data:/var/opt/mssql` | Bind mount: `-v C:\data:/var/opt/mssql` |
|---|---|---|
| Who chooses the location? | Docker (inside its VM) | You (a real folder on your PC) |
| Best for | Database files and anything else the app owns | Sharing source code or config files with a container |
| On Windows | Fast | Slower (files cross the Windows ↔ Linux border); permission problems are common |

Docker tells them apart by the left side: a plain name means a volume, and a path means a bind mount.

### ⚠️ A trap to remember for later
SQL Server writes the `sa` password **into its `master` database, and that database lives on the volume.**
`MSSQL_SA_PASSWORD` is only used the very first time, when the volume is empty. If you change the variable later
and reuse the old volume, the old password still wins. Stage 5 turns this into a drill.

**In your own words** (session log, 2026-07-14):
> "the container writable layer is ephemeral (dies on `docker rm`); a volume is a separate object with its own
> lifecycle that survives it" · "a volume doesn't 'contain' the container filesystem: it's separate and mounted
> *into* the container"

### 🏆 Achievement unlocked: *Data Survivor*
You can make data outlive its container, and you know exactly when data is lost and when it isn't.

---

## Stage 2 — Your first Dockerfile

**Status:** ✅ Complete (2026-07-16; `.dockerignore` added 2026-08-13)

### 🎯 Mission
Stop using only other people's images and build **your own**, with MarketerSystem inside. The first version is
deliberately "naive" (crude). You feel its problems now, so the fixes in Stage 3 make sense.

### 🧠 Concept: a Dockerfile is a recipe of instructions
It's a file named exactly `Dockerfile` (no extension!), with one instruction per line. Docker runs the
instructions from top to bottom, and the result is an image.

| Instruction | What it does | .NET comparison |
|---|---|---|
| `FROM <image>` | Start from an existing image | Like inheriting from a base class |
| `WORKDIR /path` | "cd" into a folder inside the image (and create it if needed) | (none) |
| `COPY <src> <dest>` | Copy files from the build context into the image | Like copying your files to a build server |
| `RUN <command>` | Run a command **while building** | `dotnet restore`, `dotnet publish` |
| `ENTRYPOINT [...]` | The command that runs **when a container starts** | `Main()` |
| `EXPOSE 8080` | *Documents* the port the app listens on. It does NOT publish it (that's `-p`) | A comment that tools can read |
| `ENV KEY=value` | Bakes an environment variable into the image | A default config value |

### 🧠 Concept: build time vs. run time (your own aha moment)
```
   BUILD TIME  (docker build)              RUN TIME  (docker run)
   FROM, WORKDIR, COPY, RUN                ENTRYPOINT
   happens once, on your PC                happens every time a container starts
   result: an IMAGE                        result: a running PROCESS
```
That's why the naive image needs the SDK: `RUN dotnet publish` runs the compilers at build time.

### 🧠 Concept: an image name is an address
```
   mcr.microsoft.com / dotnet/sdk : 10.0
   \_______________/   \________/   \__/
       registry        repository   tag
```
With no registry, Docker uses Docker Hub. With no tag, it uses `:latest`. Your first attempt had English words
after `FROM`, and Docker read them as extra arguments: `FROM requires either one or three arguments` (Bug Museum #3).

### 🧠 Concept: the build context
The final `.` in `docker build -t marketer-api:naive .` means "send this folder to the Docker engine". That folder,
with all its subfolders, is the **build context**, and `COPY` can only see files inside it. Remember picture 4.4:
the engine lives in a separate Linux VM, so the context is really *uploaded*. It's like zipping your project
and sending it to a build server.

`.dockerignore` is `.gitignore` for that upload. Here is yours (reviewed 2026-08-13):
```
**/bin    **/obj     build output: big, Windows-specific, and it can confuse the Linux build
.git      .vs        history and IDE files: useless inside an image
CLAUDE*   docs       knowledge files: must never end up inside an image
.env                 secrets: must never end up inside an image
```
💡 It's not only about speed. `**/obj` contains your **Windows** restore results (with paths like
`C:\Users\...\.nuget`). If `COPY . .` copied them into the Linux build, they could overwrite the Linux restore
results and cause confusing build errors.

### 🧠 Concept: layers
Each `COPY` and `RUN` produces a **layer**: the filesystem changes made by that step. Instructions like
`ENTRYPOINT` or `EXPOSE` only add metadata. An image is a stack of layers, and Docker caches each layer: if a
step and its inputs haven't changed, the cached layer is reused. (You'll take advantage of this in Stage 3.)
Layers are shared too: ten images built `FROM sdk:10.0` store the SDK layers only once.

### Steps

- [x] **2.1 — Write a single-stage Dockerfile by hand:** SDK image → `WORKDIR` → `COPY . .` → `RUN dotnet publish` → `ENTRYPOINT`.
- [x] **2.2 — Build it without, then with, a `.dockerignore`.** `docker build -t marketer-api:naive .`
  The "transferring context" line near the top of the output shows how much was uploaded.
  *(Optional, if you want the numbers: rename `.dockerignore` temporarily, build, note the size, rename it back, build again.)*
- [x] **2.3 — Read the build output.** Each `[n/m]` line is one instruction.
- [x] **2.4 — Measure it.** `docker image ls` → **2.08 GB**.
  - 💡 Why so big? The image contains the whole SDK (compilers, MSBuild, NuGet), your source code, the `obj/`
    folders and the NuGet package cache, only to run a few MB of DLLs. It's like shipping the whole kitchen to
    deliver one meal. Stage 3 fixes this.
- [x] **2.5 — Run it.** `docker run --rm -p 8080:8080 marketer-api:naive`, then open `http://localhost:8080/healthz` → **503**.
  - 💡 It did **not** crash at startup. No `ASPNETCORE_ENVIRONMENT` was set, so ASP.NET Core defaulted to
    **Production**, and `Program.cs` only runs `Migrate()` in Development. The failure is **lazy**: the `/healthz`
    database probe tries to reach `(localdb)\mssqllocaldb`, which can't exist in a Linux container.
  - 💡 `launchSettings.json` is ignored inside containers. Only `dotnet run` and Visual Studio read it. In
    containers, configuration comes from **environment variables**, and Stage 4 relies on exactly that.
  - 💡 You also passed `-e ASPNETCORE_URLS=http://+:8080` back then. That's harmless but not needed: the
    .NET 8+ images already listen on port 8080 (they set `ASPNETCORE_HTTP_PORTS=8080`).
  - 💡 The terminal "hangs" after the app starts. That means success, not a freeze: a web server never exits
    (golden rule 4.2). Ctrl+C stops it, and `--rm` then deletes the container.
- [x] **2.6 — 🎤 Interview corner** *(Q1–Q3 done 2026-07-16; Q4–Q6 are new in v2)*
  1. What is the build context?
  2. Why does `.dockerignore` matter? Give two reasons.
  3. What is a layer?
  4. `RUN` vs. `ENTRYPOINT`: when does each one run?
  5. Why didn't the naive image crash at startup, even though there's no database?
  6. Does `EXPOSE 8080` make the app reachable from your browser?

**💥 Optional bonus break-it:** watch the failure happen at startup instead.
```
docker run --rm -p 8080:8080 -e ASPNETCORE_ENVIRONMENT=Development marketer-api:naive
```
🔮 What changes, and why? (Answer key → Stage 2.)

**In your own words** (session log, 2026-07-16):
> "a Dockerfile is instructions-only, no English words" · "an image name is an address" · "RUN = build time,
> ENTRYPOINT = run time" · "running an image = starting its ENTRYPOINT process; a web server never exits, so
> 'no answer' means it's serving"

### 🏆 Achievement unlocked: *Image Maker*
You can write a Dockerfile, build an image from it, and explain build context, layers and build time vs. run time.

---

## Stage 3 — Multi-stage + chiseled: ship the meal, not the kitchen

**Status:** 🟡 In progress (you are here). Your Dockerfile is already two-stage (commit `4cc73e1`, 2026-08-07).

### 🎯 Mission
Take the 2.08 GB naive image and make it:
1. **Small**: roughly 10× smaller, so there are far fewer MB to download, store and deploy
2. **Fast to rebuild**: changing one line of code shouldn't download every NuGet package again
3. **Safe**: no shell, no package manager, and not running as root

This is the Dockerfile your portfolio reviewers will read. It's also the exact image that goes to Azure in Month 2.

### 🧠 Concept 1: multi-stage builds (kitchen vs. plate)

```
  +------ stage "build"  (FROM sdk:10.0 - the KITCHEN) ------+
  |  source code, obj/, NuGet cache, compilers, MSBuild      |
  |  RUN dotnet publish  -->  /app/publish  (your DLLs)      |
  +----------------------------+-----------------------------+
                               |
                               |  COPY --from=build /app/publish .
                               |  (the waiter carries only the finished dish)
                               v
  +------ final stage  (FROM aspnet chiseled - the PLATE) ---+
  |  .NET runtime  +  your published DLLs                    |
  |  ==> THIS is your image. The kitchen is thrown away.     |
  +----------------------------------------------------------+
```

A Dockerfile can have **several `FROM` lines**. Each `FROM` starts a new **stage**. Only the **last stage**
becomes your image, and the earlier stages are thrown away after the build. `COPY --from=build` is the waiter:
it carries only the finished dish (`/app/publish`) from the kitchen to the plate.

### 🧠 Concept 2: SDK images vs. runtime images

| Image | Contains | Use it to |
|---|---|---|
| `mcr.microsoft.com/dotnet/sdk:10.0` | compilers, MSBuild, NuGet, the runtime, a full Ubuntu | **build** (the biggest image) |
| `mcr.microsoft.com/dotnet/aspnet:10.0` | the ASP.NET Core runtime and a full Ubuntu | **run** web apps |
| `mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled` | the runtime and only the bare minimum of Ubuntu | **run**, small and locked down |

Your PC works the same way: you need Visual Studio to *build* the app, but a server only needs the .NET runtime
to *run* it. (Don't trust anyone's size numbers, including the ones in this guide. Measure them yourself in 3.7.)

### 🧠 Concept 3: "chiseled" images
"Chiseled" means Ubuntu with everything your app doesn't need chiseled away. (Canonical, the company behind
Ubuntu, has a tool called `chisel` that cuts packages into tiny slices.) `noble` is the code name of
Ubuntu 24.04, "Noble Numbat".

| What's removed | Why that's good | The price you pay |
|---|---|---|
| The shell (`bash`, `sh`) and tools like `ls` and `curl` | An attacker who breaks into your app finds no tools to use | You can't `docker exec ... bash` to look around |
| The package manager (`apt`) | Fewer packages = fewer security patches (CVEs) to worry about | You can't install anything into the final image |
| The root user (it runs as a non-root `app` user) | If the app is hacked, the attacker gets fewer rights | Some file permissions need care |
| ICU and tzdata (globalization and time-zone data) | Even smaller | Apps that need culture data must use the `-extra` variant, which adds them back |

### 🧠 Concept 4: `/p:UseAppHost=false`
By default, `dotnet publish` also creates a native launcher program next to the DLL (`MarketerSysytem.Web`, with
no extension on Linux). Your ENTRYPOINT starts the app with `dotnet MarketerSysytem.Web.dll`, so the launcher is
dead weight. This flag skips it.

### 🧠 Concept 5: the layer cache (the key to fast rebuilds)
Docker walks through your Dockerfile from top to bottom. For each step it asks: "has this step, or any of its
input files, changed since last time?"
- **No** → it reuses the cached layer (`CACHED` in the output). Instant.
- **Yes** → it rebuilds this layer, **and every layer below it**, because each layer sits on top of the one before.

```
  YOUR CURRENT build stage            after you change ONE line of C#
  ------------------------            -------------------------------
  FROM .../sdk:10.0 AS build          CACHED
  WORKDIR /src                        CACHED
  COPY . .                            CHANGED  (one .cs file is different)
  RUN dotnet publish ...              RUNS AGAIN: restore (ALL NuGet packages)
                                                  + compile + publish
```

`dotnet restore` (downloading packages) is the slow part, and it depends only on the **project files**
(`*.csproj`, `Directory.*.props`), not on your C# code. So the trick is to copy the project files first, run
restore, and copy the code only after that:

```
  WITH THE RESTORE TRICK              after the same one-line C# change
  ----------------------              ---------------------------------
  FROM .../sdk:10.0 AS build          CACHED
  WORKDIR /src                        CACHED
  COPY <the 2 props files>            CACHED
  COPY <the csproj files>             CACHED   (project files didn't change)
  RUN dotnet restore ...              CACHED   <-- the slow part is skipped!
  COPY . .                            CHANGED
  RUN dotnet publish --no-restore     RUNS     (compile only: much faster)
```

### Steps

- [x] **3.1 — Draft a two-stage Dockerfile.** *(Your draft, commit `4cc73e1`, 2026-08-07: `sdk:10.0 AS build` →
  `COPY . .` → `dotnet publish ... -o /app/publish /p:UseAppHost=false` → `aspnet:10.0-noble-chiseled` →
  `COPY --from=build /app/publish .` → `ENTRYPOINT`. That's a clean, correct shape for a first multi-stage build.)*

- [ ] **3.2 — Build it under a new tag**, so you can compare it with the naive image:
  ```
  docker build -t marketer-api:multi .
  ```
  - 🔮 (a) Will the *first* build be faster than the naive one? (b) How big will the image be?
  - 👀 Each output line is labeled with its stage: `[build 1/4]` and so on for the kitchen, and `[stage-1 1/3]` and
    so on for the final stage. An unnamed stage gets a number; you could write `AS final` to get nicer labels.
  - Then run `docker image ls marketer-api` to see both tags side by side, and write the sizes into the 📏 table in step 3.7.
  - ⚠️ If your Docker shows two size columns, compare the same column for both images.

- [ ] **3.3 — Run it… 💥 surprise!**
  ```
  docker run --name api-multi -p 8080:8080 marketer-api:multi
  ```
  (No `--rm` this time. You'll see why.)
  - 🔮 Will it behave like the naive image (it starts, and `/healthz` → 503)?
  - 👀 Reality: it probably crashes **immediately**, before `/healthz` even exists.
  - Your job: **diagnose it with the debugging loop before you read the answer.** Use the hint ladder, one hint at a time:
    1. `docker ps -a`: what's the exit code? Look it up in the exit code decoder (section 5).
    2. `docker logs api-multi`: read the **first line** carefully. What is it looking for?
    3. Read the last row of the chiseled table again (Concept 3).
    4. Open `MarketerSysytem.Web/MarketerSysytem.Web.csproj` and read line 4.
    5. Still stuck? Answer key → 3.3.
  - 💡 Why no `--rm`: with `--rm`, a crashed container is deleted immediately, together with its logs.
    **`--rm` destroys the crime scene.** Use it for experiments that work, and leave it off while debugging.
  - 🎖️ This is a **real** bug. The original answer key (the spec) had it too. It was corrected on 2026-10-08,
    when this guide was written. Designs on paper miss things; running the real thing is what finds them.

- [ ] **3.4 — Fix it, rebuild, and run it again.** Choose a fix. The Answer key explains the options, and the
  recommended one is tiny: one suffix on one line of your Dockerfile. Then:
  ```
  docker rm api-multi
  docker build -t marketer-api:multi .
  docker run --rm --name api-multi -p 8080:8080 marketer-api:multi
  ```
  - 👀 The app starts and waits for requests. `http://localhost:8080/healthz` → **503** again.
  - 💡 That 503 is **progress**. You're back to the naive image's behavior (no database yet; that's Stage 4),
    but in a much smaller and safer image. Measure the size again: the fix adds a little.

- [ ] **3.5 — The restore-cache trick.** Rewrite the **build stage** so that `dotnet restore` gets its own cached layer:
  1. Copy only `Directory.Build.props` and `Directory.Packages.props`. Restore needs them: they hold the target framework and every package version.
  2. Copy only the `.csproj` files of the projects the Web app needs: **7 of the 8**. 🤔 Which one isn't needed in the image?
     Put each one into its own folder, using the same layout as the repo.
  3. `RUN dotnet restore`. 🤔 Should you restore the `.sln` or the Web `.csproj`? Think about what each one needs.
  4. Now `COPY . .` (everything else).
  5. `RUN dotnet publish`, adding `--no-restore`. 🤔 Why?
  - ⚠️ **Linux is case-sensitive.** On Windows, `marketersysytem.web` and `MarketerSysytem.Web` are the same folder.
    Inside the Linux build they are **different** folders. Copy each path with the exact casing from the repo,
    and remember that both spellings are real (`MarketerSystem.*` and `MarketerSysytem.Web`).
  - ⚠️ `COPY a/a.csproj a/`: the trailing slash on the destination means "into this folder". Without it,
    Docker may create a *file* named `a`.
  - ⚠️ One `COPY` with several files and a single destination puts all the files into ONE folder. That breaks
    the `ProjectReference` paths (`..\MarketerSystem.Domain\...`). Use one `COPY` per project.

- [ ] **3.6 — Prove that the cache works.** Two experiments:
  - **A: a code change.** Change one line of C# (for example, add a comment in `Program.cs`) and rebuild.
    🔮 Which steps will say `CACHED`? 👀 Restore should be `CACHED`, and only `COPY . .` and publish run again.
    Note the total time from the `[+] Building ...s` line.
  - **B: a project change.** Add a harmless comment inside a `.csproj` (like `<!-- cache test -->`) and rebuild.
    👀 This time restore runs again too. Remove the comment afterwards.
  - 💡 Docker compares file **contents**, not dates. Saving a file without changing it, or only updating its
    timestamp, doesn't break the cache.

- [ ] **3.7 — 📏 Measure.**

  | What | Your number |
  |---|---|
  | Naive image size (Stage 2) | **2.08 GB** |
  | Multi-stage image size (after the fix) | ______ |
  | How many times smaller? | ______ × |
  | Rebuild time after a code-only change, *before* the restore trick | ______ s |
  | Rebuild time after a code-only change, *after* the restore trick | ______ s |

- [ ] **3.8 — Prove "no shell" and "not root".**
  ```
  docker run -d --name api-multi -p 8080:8080 marketer-api:multi
  docker exec -it api-multi bash
  docker exec -it api-multi sh
  ```
  - 👀 Both fail with something like `executable file not found in $PATH`. There's no shell, and not even `ls`.
  - Compare: `docker exec -it learn-sql bash` works (if you still have a SQL container), because the SQL Server image is a full Ubuntu.
  - Check which user each image runs as:
    ```
    docker inspect --format "{{.Config.User}}" marketer-api:multi
    docker inspect --format "{{.Config.User}}" marketer-api:naive
    ```
    👀 The chiseled image shows a non-root user (a name like `app` or a number like `1654`). The naive image
    shows nothing, and empty means **root**.
  - Clean up: `docker rm -f api-multi`

- [ ] **3.9 — Compare with the answer key.** Open the Dockerfile section of the spec now. For each difference
  between your file and the spec, decide: is mine wrong, is the spec's version better, or are both fine? Things to
  look at: stage names, `EXPOSE`, the order of the `COPY` lines, and `--no-restore`.

- [ ] **3.10 — 🎤 Interview corner**
  1. What is a multi-stage build, and why would you use one?
  2. Why do you copy the `.csproj` files before the source code?
  3. What does "chiseled" mean? Name one advantage and one disadvantage.
  4. Your app runs fine in the SDK image but crashes in the chiseled image with an ICU error. Why, and how do you fix it?
  5. Why `/p:UseAppHost=false`?
  6. What does `EXPOSE` do, and what does it NOT do?
  7. Why does running as non-root matter?

### 🏢 At work
CI pipelines (GitHub Actions, Azure DevOps) run `docker build` on every commit. With a good layer cache, a
code-only build takes seconds instead of minutes, and a ~200 MB image deploys much faster, and costs less to
store, than a 2 GB one. Security scanners (like Trivy or Docker Scout) count the vulnerable packages in images,
and chiseled images usually have very few.

### 🏆 Achievement unlocked: *Image Diet Coach*
*(Unlocks when you finish this stage.)* You can turn a 2 GB image into a small, safe, fast-to-rebuild one, and
explain every line of the Dockerfile to a reviewer.

---

## Stage 4 — Docker Compose: the real deliverable

**Status:** ⬜ Not started

### 🎯 Mission
With one command, `docker compose up`, start SQL Server **and** your API in the right order, connected to each
other, with the database created, migrated and seeded. **This stage's output IS the Month-1 deliverable** for your portfolio.

### 🧠 Concept 1: what Compose adds over `docker run`
Until now you've typed long `docker run` commands by hand. That doesn't scale:
- You would have to remember every flag of every container.
- You would have to start them in the right order.
- The containers need a way to find each other.

Compose solves this with one YAML file that *describes* the whole system: the containers (called **services**),
their settings, the volumes, and a private network. `docker compose up` and `docker compose down` then manage
everything together. It's like a `.sln` file: it doesn't contain the code, it lists the projects and how they belong together.

### 🧠 Concept 2: the network and DNS (why `Server=db` works)

```
  YOUR PC                        COMPOSE NETWORK (private, with built-in DNS)
                                 +-----------------------------------+
  browser -- localhost:8080 -----|--> [ web ]  ASP.NET API           |
                                 |       |                           |
                                 |       | Server=db,1433            |
                                 |       v                           |
  SSMS ----- localhost:1433 -----|--> [ db ]   SQL Server            |
                                 |       |                           |
                                 |       +-- volume "mssql_data"     |
                                 +-----------------------------------+
```

Compose creates a private network for your project. On that network, **every service name is also a hostname.**
The `web` container reaches SQL Server at `db:1433`, because Docker's built-in DNS translates `db` into the IP
address of the db container.

⚠️ **The #1 beginner trap:** using `localhost` in the connection string. Inside the `web` container, `localhost`
means **the web container itself**: not your PC, and not the db container. There's no SQL Server inside the web container.

⚠️ **The #2 trap:** the **host** port mapping (`1433:1433`) is only for *you* (SSMS on Windows). Traffic between
containers doesn't use it: `web` talks to `db` directly on the private network, on container port 1433. You could
even remove the db's `ports:` section completely, and the app would still work (you just couldn't connect with SSMS).

### 🧠 Concept 3: healthcheck vs. depends_on ("started" is not "ready", again!)
Remember Stage 0: SQL Server needs 10–30 seconds after it starts before it accepts connections. Your API starts in
about 2 seconds and *immediately* runs `Migrate()`. If the API wins that race, it crashes.

- `depends_on: db` alone only means "start db **before** web". It does NOT wait until db is ready.
- A **healthcheck** is a command that Docker runs inside the container every few seconds to ask "are you
  really OK?". For SQL Server that means: log in and run `SELECT 1`. Exit code 0 = healthy.
- `depends_on` with `condition: service_healthy` means "don't start web until db's healthcheck passes".
  That combination is what you need.

| Healthcheck setting | Meaning |
|---|---|
| `test` | The command to run (exit code 0 = healthy) |
| `interval` | How often to run it |
| `timeout` | How long one check may take |
| `retries` | How many failures in a row before the container counts as "unhealthy" |
| `start_period` | Grace time at startup: failures during this time don't count |

### 🧠 Concept 4: configuration through environment variables
ASP.NET Core reads configuration from several places, and **later sources override earlier ones**:
```
  appsettings.json                    lowest priority
  appsettings.Development.json
  user secrets (Development only)
  ENVIRONMENT VARIABLES               <-- Compose sets these
  command-line arguments              highest priority
```
Your `appsettings.json` contains:
```json
"ConnectionStrings": {
  "MarketerDBContext": "data source=(localdb)\\mssqllocaldb;initial catalog=MarketerDB;..."
}
```
To override that nested key with an environment variable, join the levels with a **double underscore** `__`
(Linux environment variable names can't contain `:`):
```
ConnectionStrings__MarketerDBContext=Server=db,1433;Database=MarketerDB;User Id=sa;Password=...;TrustServerCertificate=True
```
In the container, the app now uses the SQL Server in `db`. On your PC (F5 in Visual Studio), it still uses
LocalDB. **No code change is needed.**
- `TrustServerCertificate=True`: SqlClient encrypts connections by default, and the SQL container uses a
  self-signed certificate. For local development, we trust it. (In production you'd use a real certificate.)
- `ASPNETCORE_ENVIRONMENT=Development` makes `Program.cs` run `Migrate()` (create and seed the database) and
  turns on Scalar. Remember: `launchSettings.json` is ignored in containers, so this has to be an env var.

### 🧠 Concept 5: `.env` and `${VARIABLE}` (keeping the password out of git)
Compose automatically reads a file named `.env` next to the compose file. In the compose file you write
`${DB_PASSWORD}`, and Compose replaces it with the value from `.env` before it starts anything.
- `.env` holds your real password and is **never committed** (it's in `.gitignore`).
- `.env.example` is a template with a fake value. It *is* committed, so other people know what to create.

⚠️ **Single vs. double dollar sign:** `${DB_PASSWORD}` is replaced by **Compose**, on your PC, when it reads the
file. Sometimes you want the **container's shell** to expand a variable later, at run time instead. The
healthcheck does this with `MSSQL_SA_PASSWORD`, which exists inside the db container. Writing `$$MSSQL_SA_PASSWORD`
tells Compose: "leave this alone, it's a literal `$`".

### Steps

- [ ] **4.1 — Pre-flight: free your ports.** Run `docker ps`. If `learn-sql` or any other container uses port
  1433 or 8080, stop and remove it. Otherwise Compose fails with `port is already allocated` (Stage 5 turns this into a drill).

- [ ] **4.2 — Remove the HTTPS redirection.** Delete `app.UseHttpsRedirection();` from `MarketerSysytem.Web/Program.cs`.
  - 💡 Why: the container only speaks HTTP on port 8080. With no HTTPS port, this middleware only logs a warning
    (`Failed to determine the https port for redirect`) and does nothing useful. In the cloud, HTTPS is handled at the **edge**:
  ```
   browser --HTTPS--> [ Azure App Service front end ] --HTTP--> your container :8080
                       (the certificate lives here)
  ```
  That's the standard cloud setup (it's called "TLS termination"), not a security hole.
  - Run `dotnet build` and `dotnet test` afterwards. Is everything still green?

- [ ] **4.3 — Create `.env` and `.env.example`** in the repo root.
  - `.env`: `DB_PASSWORD=` followed by a strong password.
  - `.env.example`: `DB_PASSWORD=ChangeMe_Str0ng!`, plus a comment line (`# ...`) that explains SQL Server's
    rule (8+ characters, from 3 of: uppercase, lowercase, digits, symbols).
  - Add `.env` to `.gitignore`, then prove it worked: `git check-ignore -v .env` prints the matching `.gitignore`
    line. (No output means NOT ignored, and that's dangerous!)
  - ⚠️ **Password characters:** use letters, digits and `!`, `_` or `-`. Avoid `$` (Compose and PowerShell treat
    it as a variable), quotes, backticks, `#`, spaces and `<>` (Bug Museum #1).
  - ⚠️ **Create `.env` with VS Code or Notepad, not with `echo ... > .env` in Windows PowerShell.** PowerShell 5.1
    can write the file as UTF-16, which Compose can't read properly. You would see
    `The "DB_PASSWORD" variable is not set. Defaulting to a blank string.`
  - ⚠️ **The Notepad trap** (Bug Museum #2): make sure the file is saved as `.env`, not `.env.txt`. In the Save
    dialog, choose "All files", or put the name in quotes: `".env"`.

- [ ] **4.4 — Explore: find `sqlcmd` inside the SQL Server image.** Your healthcheck needs SQL Server's
  command-line client. Where is it? Find out yourself. The SQL image is a full Ubuntu, so it has a shell:
  ```
  docker run -d --name explore-sql -e "ACCEPT_EULA=Y" -e "MSSQL_SA_PASSWORD=Learn_Sql_2026!" mcr.microsoft.com/mssql/server:2022-latest
  docker exec -it explore-sql bash
  ```
  Inside, run `ls /opt` and look around (`ls /opt/<folder>/bin`). Found `sqlcmd`? Wait about 20 seconds for SQL
  Server to start, then try it (still inside the container):
  ```
  <the-path-you-found>/sqlcmd -S localhost -U sa -P 'Learn_Sql_2026!' -C -Q "SELECT @@VERSION"
  ```
  - 👀 SQL Server's version text. You just ran a query from *inside* the container, and it's exactly the kind
    of command your healthcheck will run (with `SELECT 1`).
  - 🤔 Try it once **without** `-C`. What happens, and why?
  - Type `exit` to leave the container, then run `docker rm -f explore-sql`.
  - Note: there's no `-p` here. You don't need the host port, because you ran sqlcmd inside the container.

- [ ] **4.5 — Write `docker-compose.yml` yourself.** Your file must contain:
  - **A `db` service:** the SQL Server 2022 image; the env vars `ACCEPT_EULA` and `MSSQL_SA_PASSWORD` (from
    `${DB_PASSWORD}`); port `1433:1433`; a named volume mounted at `/var/opt/mssql`; and a healthcheck that runs
    `sqlcmd ... SELECT 1` (use what you found in 4.4, with `$$` for the password variable).
  - **A `web` service:** `build: .` (use the Dockerfile in this folder); `depends_on` with
    `condition: service_healthy`; the env vars `ASPNETCORE_ENVIRONMENT` and `ConnectionStrings__MarketerDBContext`;
    and port `8080:8080`.
  - **A top-level `volumes:` section** that declares your named volume.

  YAML survival rules:
  - Indent with **spaces**, never tabs. Two spaces per level is the convention.
  - `key: value` needs the space after the colon.
  - Put strings that contain special characters in quotes.
  - ⚠️ Don't add `version: "3.8"` at the top. Old tutorials do this; modern Compose ignores it and warns that it's obsolete.
  - ⚠️ Old tutorials also write `docker-compose` with a hyphen. That's the retired v1 tool. Use `docker compose` with a space.

  Check your file before you run it:
  ```
  docker compose config
  ```
  - 👀 It prints the final configuration with `${DB_PASSWORD}` already replaced. If the password is empty, `.env`
    wasn't read. If there's a YAML error, it tells you the line. (⚠️ This output shows your password, so don't post it anywhere.)

- [ ] **4.6 — Launch!**
  ```
  docker compose up --build
  ```
  - 🔮 Predict the order of events *before* you press Enter.
  - 👀 Watch the logs. Each line starts with the service name, like `db-1 |` and `web-1 |`:
    1. The web image is built (with your Stage 3 Dockerfile).
    2. `db` starts and prints SQL Server's startup messages.
    3. `db` becomes **healthy**: the healthcheck passed.
    4. Only now does `web` start. EF Core applies the migrations (you'll see SQL `CREATE TABLE` and `INSERT`
       logs), and then `Now listening on: http://[::]:8080`.
  - Container names follow the pattern `<project>-<service>-<number>`, for example `marketersysytem-db-1`.
    The project name comes from the folder name.
  - Tip: `docker compose up --build -d` runs everything in the background. Then `docker compose logs -f web`
    follows one service, and `docker compose ps` shows each service's health.

- [ ] **4.7 — Verify the whole chain.**

  | Check | How | Expect |
  |---|---|---|
  | Health | browser: `http://localhost:8080/healthz` | `Healthy` (200). The DB probe works now! |
  | API docs | browser: `http://localhost:8080/scalar/v1` | the Scalar UI |
  | Real data | browser, or `Invoke-RestMethod http://localhost:8080/api/Distributor` | the **2 seeded distributors** |
  | Database | SSMS → `localhost,1433`, `sa`, the password from `.env` | the database `MarketerDB` with all the EF tables |

  - ⚠️ In Windows PowerShell, `curl` is an alias for `Invoke-WebRequest`, not the real curl. Use `curl.exe` or `Invoke-RestMethod` (short form: `irm`).
  - 💡 That one `GET /api/Distributor` request proves everything at once: network + DNS + password +
    migrations + seed data + your API.

- [ ] **4.8 — stop vs. down vs. down -v.**
  - `docker compose stop` → the containers stop but still exist. `docker compose start` brings them back.
  - `docker compose down` → removes the containers and the network, but **keeps the volume**. Run `up` again: 🔮 is the data still there?
  - `docker compose down -v` → also **deletes the volume**. Run `up` again: you get a brand-new database, and
    the migrations and seed data run from scratch.
  - 💡 The from-scratch run only works because the seed data is **deterministic**. Earlier in this project, the
    seeds used `DateTime.Now`, and implicit time-zone conversions baked your PC's `+04:00` offset into the EF model.
    Containers run in **UTC**, so EF thought the model had changed, and the app crashed at startup *only inside
    Docker*. That was fixed on 2026-06-11 with fixed values and an explicit `TimeSpan.Zero` offset. (The full
    story is in `CLAUDE-docker.md`.)

- [ ] **4.9 — Compare with the answer key** (the spec's docker-compose.yml and Secrets sections). Reconcile every difference.

- [ ] **4.10 — 🎤 Interview corner**
  1. What does Compose add over plain `docker run`?
  2. Inside the `web` container, why does `Server=db` work, but `Server=localhost` doesn't?
  3. What's the difference between `depends_on` and a healthcheck? Why do you need both?
  4. How does `ConnectionStrings__MarketerDBContext` override `appsettings.json`?
  5. Why keep the password in `.env`, and why commit `.env.example`?
  6. What's the difference between `docker compose down` and `docker compose down -v`?
  7. Why remove `UseHttpsRedirection`? Isn't HTTPS important?

### 🏢 At work
Teams use Compose to give every developer the same local environment with one command: database, cache, message
broker and the app. In production, the same images usually run on Kubernetes, Azure Container Apps or Azure App
Service instead of Compose.

### 🏆 Achievement unlocked: *Orchestra Conductor*
*(Unlocks when you finish this stage.)* You can describe a multi-container system in one file and start it with
one command, and you understand networks, DNS, healthchecks and config overrides.

---

## Stage 5 — Break & fix drills

**Status:** ⬜ Not started

### 🎯 Mission
Make the debugging loop a reflex. In each drill: **predict** the failure, **break** the system, **diagnose** it
from scratch with the loop, and **fix** it. Write down what you saw. Try to do the drills without notes.

The Compose versions of the debugging loop:
```
docker compose ps                    # the state and health of every service
docker compose logs <service>        # one service's logs
docker inspect <container-name>      # same as before
docker compose exec db bash          # a shell inside a service (not web: it's chiseled!)
```

- [ ] **5.1 — The password that wouldn't change.** Start with a working stack whose volume holds data. Change
  `DB_PASSWORD` in `.env` to a *different* strong password, then run `docker compose up -d` (no `-v`!).
  - 🔮 Compose recreates `db` with the new password variable. Will everything work?
  - Diagnose with `docker compose ps` (look at the health), `docker compose logs db`, and
    `docker inspect --format "{{json .State.Health}}" marketersysytem-db-1`.
  - Hint: Stage 1, "A trap to remember for later".
  - Fix it. There are three ways. 🤔 Which ones keep your data?

- [ ] **5.2 — The wrong password in only one place.** Put the working password back. Now break **only** the web
  side: in `docker-compose.yml`, temporarily replace `${DB_PASSWORD}` inside the connection string with a wrong
  password. Run `docker compose up -d`.
  - 🔮 Which service fails this time, and how is it different from 5.1?
  - Diagnose with `docker compose ps` and `docker compose logs web`. Look for the SQL error number.
  - Fix it and run `up -d` again.

- [ ] **5.3 — Pull the plug on the database.** With the stack running:
  ```
  docker compose stop db
  ```
  - 🔮 What will `/healthz` and `/api/Distributor` return now?
  - Check both in the browser, then look at the latest errors in `docker compose logs web`.
  - Now run `docker compose start db`, wait about 20 seconds, and try both URLs again **without restarting web**.
  - 🔮 Will the API recover by itself?

- [ ] **5.4 — The race condition.** In `docker-compose.yml`, change web's `depends_on` to the short form (only
  `- db`, without the `condition`). Then start from cold:
  ```
  docker compose down -v
  docker compose up
  ```
  - 🔮 What will happen to web?
  - Run the experiment **three times**. Do you get the same result every time?
  - 💡 Race conditions are nasty because they're **intermittent**: they can pass on a fast PC and fail on a slow
    CI server. Healthchecks with `condition: service_healthy` remove the race, instead of hoping to win it.
  - Restore the healthy version when you're done.

- [ ] **5.5 — The port conflict.** Start any container on host port 1433 (for example, your Stage 0 `learn-sql`
  command), then run `docker compose up`.
  - 👀 An error like `Bind for 0.0.0.0:1433 failed: port is already allocated`.
  - Fix it **without** stopping the other container: change the db's mapping to `1434:1433`.
  - 🔮 Do you also need to change the connection string in `web`? (This one surprises many people.)

- [ ] **5.6 — The mystery sabotage.** Ask a friend, Claude or Cowork to secretly break **one** thing in your
  compose file, `.env` or Dockerfile. Then diagnose it cold.

- [ ] **5.7 — Housekeeping: where did my disk space go?**
  ```
  docker system df
  ```
  - 👀 The space used by images, containers, volumes and the **build cache** (multi-stage builds create a lot of it).

  | Command | What it deletes | Safe? |
  |---|---|---|
  | `docker container prune` | stopped containers | ✅ |
  | `docker image prune` | "dangling" images (old, untagged builds) | ✅ |
  | `docker builder prune` | the build cache | ✅ (the next build is slower) |
  | `docker system prune` | all of the above, plus unused networks | ✅ read the prompt |
  | `docker volume prune` | unused volumes (newer Docker versions: anonymous ones only, unless you add `-a`) | ⚠️ with `-a` it can delete your database! |
  | `docker system prune -a --volumes` | all unused images *and* unused volumes | 💀 read the prompt twice |

- [ ] **5.8 — 🎤 Interview corner**
  1. A container keeps exiting. Walk me through how you would debug it.
  2. What's the difference between `docker stop` and `docker kill`?
  3. Your app works on your laptop but fails in CI with a database connection error at startup. What do you suspect first?
  4. You changed a password in your environment config, but the database still accepts only the old one. Why?
  5. Which `prune` commands are safe, and which ones can lose data?

### 🏆 Achievement unlocked: *Container Detective*
*(Unlocks when you finish this stage.)* When something breaks, you don't guess: you run the loop, read the
evidence, form a hypothesis, fix the problem and verify the fix.

---

## 🎓 Graduation

- [ ] Explain image, container, layer, volume, network and Compose to a rubber duck (or a friend) without notes. Use the analogies from section 4.
- [ ] From a fresh clone in a new folder: `git clone` → `copy .env.example .env` (and set a password) → `docker compose up --build` → `/api/Distributor` returns data.
- [ ] Write the **"Run with Docker"** section of the README yourself: prerequisites (Docker Desktop with WSL2), the
  `.env` setup, the one command, the URLs, how to connect with SSMS, and troubleshooting (password rules, ports 1433/8080 already in use, a slow first pull).
- [ ] Commit the Month-1 files: `Dockerfile`, `.dockerignore`, `docker-compose.yml`, `.env.example`, `.gitignore`
  (with `.env`), `Program.cs` (without HTTPS redirection) and `README.md`. Double-check that `git status` does NOT show `.env`.
- [ ] Tell Claude **"docker learning, I graduated"**, and it will update `CLAUDE.md` and `CLAUDE-docker.md` with
  what shipped. **Month 1 done!** 🎉

---

# Part 3 — Reference

## 🏛️ Your Bug Museum (lessons you already paid for)

Every senior developer has a museum like this. Each exhibit is a lesson you'll never have to learn again.

| # | Exhibit | What happened | The lesson |
|---|---|---|---|
| 1 | **The bracket password** (2026-07-13) | You typed `MSSQL_SA_PASSWORD=<ZuraTest1>` and kept the angle brackets from a template | The quotes protected the special characters from the shell, so the brackets became part of the password. Placeholders in docs aren't meant to be typed. |
| 2 | **`Dockerfile.txt`** | Notepad silently added `.txt`, and Windows hid the extension | `docker build` looks for a file named exactly `Dockerfile`. Turn on "File name extensions" in Explorer (View → Show). |
| 3 | **English inside a Dockerfile** | First `**single-stage**`, then `FROM the .NET SDK image mcr...` | A Dockerfile contains only instructions, and `FROM` takes an image address: `FROM requires either one or three arguments`. |
| 4 | **`run` vs. `start`** (2026-07-14) | `docker run learn-sql` → "image not found"; then re-creating it hit a name conflict | `run` takes an **image** and always creates a **new** container. Restart an existing one with `docker start <name>`. |
| 5 | **The two faces of `-a`** (2026-07-14) | `-a` worked on `ps` but did something strange on `run` | Flags belong to subcommands: `ps -a` = `--all`, but `run -a` and `start -a` = `--attach`. When in doubt, check `docker <command> --help`. |
| 6 | **The invisible container** (2026-07-13) | Docker Desktop showed nothing during the SQL Server download | A container is created only after the image download finishes. The terminal was still pulling ~1.5 GB. |
| 7 | **"It's hanging!"** (2026-07-16) | `docker run` of the API gave "no answer" | A web server never exits, so the "hang" means it's serving. Test it from a browser or a second terminal. |
| 8 | **The lazy 503** (2026-07-16) | You expected a crash and got a running app with `/healthz` = 503 | Containers default to **Production**, and `Migrate()` only runs in Development. Read the code, not your assumptions. |
| 9 | **Docker isn't running** (seen on PC 1, 2026-10-08) | `failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine` | The CLI is only a client. Start Docker Desktop first, and check with `docker version`. |
| 10 | *(empty: your next exhibit is probably waiting in Stage 3)* | | |

---

## ⌨️ Command cheat sheet

```
IMAGES
  docker pull <image>                    download an image
  docker image ls                        list images (with sizes)
  docker image rm <image>                delete an image
  docker build -t name:tag .             build an image from ./Dockerfile

CONTAINERS
  docker run [flags] <image>             pull + create + start a NEW container
      --name x   -d   -p host:container   -e KEY=value   -v volume:/path   --rm
  docker ps            docker ps -a      running containers / all containers
  docker stop <name>                     polite stop (SIGTERM, then SIGKILL after 10 s)
  docker start <name>                    start an existing, stopped container
  docker rm <name>     docker rm -f      remove / kill + remove

DEBUGGING (the loop)
  docker ps -a
  docker logs <name>                     (-f = follow live)
  docker inspect <name>                  (--format "{{.State.ExitCode}}")
  docker exec -it <name> bash            (not on chiseled images)

VOLUMES
  docker volume ls    docker volume inspect <v>    docker volume rm <v>

COMPOSE
  docker compose config                  validate the file + show the final config
  docker compose up --build   (-d)       build + start everything (-d = in the background)
  docker compose ps                      state + health of every service
  docker compose logs -f <service>       follow one service's logs
  docker compose stop / start            pause / resume
  docker compose down   (-v)             remove containers + network (-v: volumes too!)

CLEANUP
  docker system df                       what is using disk space
  docker system prune                    remove unused things (read the prompt)
```

**PowerShell notes**
- `curl` isn't the real curl in Windows PowerShell. Use `curl.exe` or `Invoke-RestMethod`.
- Inside double quotes, `$word` is a variable. Values that contain `$` need single quotes (or better: avoid `$` in passwords).
- Line continuation in PowerShell is a backtick `` ` ``, while bash uses `\`. Or just keep each command on one line.

---

## 🔭 What comes next (Month 2 preview)

- Your image is pushed to a registry (Azure Container Registry). It's like `git push`, but for images.
- Azure App Service runs the **same image**: the one you built in Stage 3, unchanged.
- The `db` container is replaced by **Azure SQL Database**, and `.env` is replaced by **Azure Key Vault**.
- Migrations move out of app startup and into a deployment step.
- HTTPS is handled by Azure's front end. That's exactly why you removed `UseHttpsRedirection` in step 4.2.

---

## 🔑 Answer key (spoilers!)

```
  ====================================================================
    STOP! Answers below. Try every question yourself first.
    The point is the thinking, not the answer.
  ====================================================================
```

### Stage 0
1. **Image vs. container.** An image is a read-only template made of layers, downloaded once. A container is a
   running (or stopped) instance of an image, with its own writable layer on top. One image gives many
   containers, like one class gives many objects.
2. **Does a container ID mean the app works?** No. `-d` only means the process *started*, and it can die one
   second later (the weak password!). Check `docker ps` (is it still Up?) and `docker logs` (is there a ready message, or errors?).
3. **Where LearnDB lives.** In the container's writable layer, on the disk of Docker Desktop's Linux VM.
   `docker rm` deletes it forever. That's Stage 1.
4. **`run` vs. `start`.** `run` = pull + create + start a **new** container from an image. `start` = start an
   **existing** stopped container, with the same writable layer and the same data.
5. **Two containers on port 1433.** That's fine inside the containers, because each one has its own network. On
   the host side, only one container can publish host port 1433, so map the second one to another host port (`-p 1434:1433`).

### Stage 1
1. `docker rm` deletes the container's writable layer, so data written there is lost. Data written to a mounted
   volume survives: the volume has its own life cycle and is only deleted by `docker volume rm` (or by
   `docker compose down -v`, or by a prune).
2. The container's filesystem = the image layers + a writable layer, tied to that one container. A volume is
   separate storage, managed by Docker and mounted *into* a container at a path. It can be attached to new containers again.
3. Don't remove the container! Get the data out first. For example, run
   `BACKUP DATABASE LearnDB TO DISK = '/var/opt/mssql/data/LearnDB.bak'` in SSMS, then copy the backup to your PC
   with `docker cp learn-sql:/var/opt/mssql/data/LearnDB.bak .`. Then restore it in a new container that uses a
   volume. (`docker cp` works on stopped containers too.)
4. Named volume: Docker chooses and manages the location (inside its VM), which is best for databases. Bind
   mount: you choose a real folder on your PC, which is best for sharing source code or config files. On Windows,
   bind mounts are slower and often have permission problems.

### Stage 2
1. **The build context** is the folder (with its subfolders) that is sent to the Docker engine when you run
   `docker build <path>`. `COPY` can only see files inside it. On Windows it's uploaded to the engine in the Linux VM.
2. **Why `.dockerignore` matters:** (a) a smaller upload means faster builds; (b) it keeps secrets (`.env`) and
   private files out of images; (c) it stops your Windows `bin`/`obj` folders from confusing the Linux build;
   (d) it improves caching, because changes to junk files no longer invalidate `COPY . .`.
3. **A layer** is the set of filesystem changes produced by one Dockerfile instruction (`COPY`, `RUN`). An image
   is a stack of layers. Each layer is cached and can be shared between images.
4. **`RUN` vs. `ENTRYPOINT`:** `RUN` executes at **build** time, and its result is saved in a layer.
   `ENTRYPOINT` is stored as metadata and executes at **run** time, every time a container starts.
5. **Why there was no crash at startup:** no `ASPNETCORE_ENVIRONMENT` means **Production**. `Program.cs` only
   calls `Migrate()` in Development, so nothing touches the database at startup. The first database access (the
   `/healthz` probe or an API call) fails, giving 503 or 500.
6. **`EXPOSE`** is documentation only: it records which port the app listens on, and tools can read it. It does
   **not** publish the port. Only `-p` (or `ports:` in Compose) does that.
- **Bonus (Development mode):** now `Migrate()` runs at startup and immediately tries to connect to
  `(localdb)\mssqllocaldb`. SqlClient throws an error saying, roughly, that LocalDB is not supported on this
  platform. The app crashes and the container exits. It's the same root cause as the 503, but now it fails
  *early*, and failing early is usually better.

### Stage 3
- **3.2 predictions:** (a) The first build is *not* faster. The build stage does the same work as before (plus
  it downloads the runtime image). The wins are the size, and later (3.5) the rebuild speed. (b) Roughly 10×
  smaller than 2.08 GB, because the final image holds only the runtime and your published DLLs.
- **3.3: the ICU crash, explained.**
  - Exit code: probably `134` (aborted: the .NET runtime calls `FailFast` on purpose).
  - The log says: `Process terminated. Couldn't find a valid ICU package installed on the system. Please install
    libicu (or icu-libs) using your package manager and try again. Alternatively you can set the configuration
    flag System.Globalization.Invariant to true if you want to run with no globalization support.`
  - **ICU** (International Components for Unicode) is the library .NET uses on Linux for culture data: number and
    date formats, sorting, and upper/lower-case rules for every language.
  - **Chiseled images don't include ICU**, to stay small. Usually that's fine, because the image also sets
    `DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=true`. In this "globalization-invariant mode" the app uses only
    culture-neutral rules and doesn't need ICU.
  - **But your project overrides that.** Line 4 of `MarketerSysytem.Web.csproj` says
    `<InvariantGlobalization>false</InvariantGlobalization>`. That setting is compiled into
    `MarketerSysytem.Web.runtimeconfig.json`, and **the app's own setting beats the image's environment variable**.
    So .NET says "I need ICU", looks for it, finds nothing, and stops on purpose.
  - Why did it work in the naive image? The SDK image is a full Ubuntu, with ICU included.
  - **The fix options:**
    1. ✅ **Recommended: use `mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled-extra`.** It's the same chiseled
       image (no shell, non-root), **plus ICU and tzdata**. One suffix on one line, for a few dozen MB more.
    2. Set `InvariantGlobalization` to `true`. That gives the smallest image, but it's risky here: SQL Server's
       client library (SqlClient) can need real culture data when it connects, and that's most likely why this
       project set `false` in the first place. It also changes culture-specific behavior (formatting, sorting).
       You would have to test the database connection carefully.
    3. Use the full `aspnet:10.0` image (an Ubuntu with ICU). That works, but you lose the benefits of chiseled.
  - **The bonus lesson:** the original spec said `noble-chiseled` too. Even careful designs miss things.
    **Only running the real thing proves that it works.**
- **3.5 questions:**
  - **Which project isn't needed?** `MarketerSystem.Tests`. It isn't part of the published app. Leaving it out
    also means that test-only changes never invalidate the restore cache.
  - **The `.sln` or the Web `.csproj`?** The Web `.csproj`. Restoring the `.sln` needs **every** project file
    listed in it, including Tests, which you didn't copy, so the restore would fail. Restoring the Web project
    follows its `ProjectReference`s to exactly the projects it needs.
  - **Why `--no-restore`?** The restore already ran in its own cached layer. Without the flag, publish would
    restore again: that wastes time and can hide mistakes in your restore layer.
- **3.6 B:** the csproj comment changed a file that is copied *before* the restore step, so the restore layer
  and every layer after it were rebuilt.
- **Interview corner:**
  1. A multi-stage build has several `FROM` stages in one Dockerfile. You build with the heavy SDK image, then
     copy only the output into a small runtime image. You get smaller and safer images, with no build tools in production.
  2. The restore depends only on the project files, and they change rarely. Copying them first gives the restore
     its own layer, which stays cached when you change only code.
  3. Chiseled means Ubuntu with everything unnecessary removed: no shell, no package manager, non-root by default.
     The advantages: it's small and has few vulnerabilities. The disadvantages: there's no shell to debug with,
     and no ICU or tzdata unless you use the `-extra` variant.
  4. See 3.3 above.
  5. The native launcher isn't needed, because the entrypoint runs `dotnet <app>.dll`. Skipping it saves space.
  6. `EXPOSE` documents the port, but it doesn't publish it. `-p` does that.
  7. If an attacker takes over the app, they only get an unprivileged user. That makes it much harder to damage
     the container or to escape from it.

### Stage 4
- **4.4 without `-C`:** the connection fails with a certificate error. The newer sqlcmd (from mssql-tools18)
  encrypts by default and checks the server's certificate. The container's certificate is self-signed, so it isn't
  trusted. `-C` means "trust the server certificate", the same as `TrustServerCertificate=True` in a connection string.
- **Interview corner:**
  1. Compose is one declarative, version-controlled file for a multi-container system: services, settings,
     volumes, a private network with DNS, and the start order. `up` and `down` manage all of it together.
  2. Compose's network has built-in DNS, so the service name `db` resolves to the db container. Inside `web`,
     `localhost` is the web container itself, and no SQL Server runs there.
  3. `depends_on` (the short form) only controls the start **order**. A healthcheck tests real **readiness**.
     `condition: service_healthy` combines them: web waits until db really accepts logins.
  4. ASP.NET Core loads configuration from several providers. Environment variables come after
     `appsettings*.json`, so they win. `__` stands for the `:` separator, so `ConnectionStrings__MarketerDBContext`
     means `ConnectionStrings:MarketerDBContext`.
  5. Secrets must never be in git, because the history keeps them forever, even after you delete them. `.env`
     stays local, and `.env.example` documents which variables are needed, without real values.
  6. `down` removes the containers and the network but keeps the volumes, so the data survives. `down -v` also
     deletes the named volumes, so you get a fresh database next time.
  7. HTTPS still happens, at the platform edge (Azure's front end, a reverse proxy or an ingress), which holds the
     certificate. Inside, the container speaks plain HTTP on a private network. The middleware has no HTTPS port to
     redirect to, so it only adds noise.

### Stage 5
- **5.1:** the SA password was stored in the `master` database, on the volume, during the **first** start.
  `MSSQL_SA_PASSWORD` is ignored when the volume already contains data. Now the healthcheck uses the *new*
  password → `Login failed for user 'sa'` → db becomes **unhealthy** → `web` never starts (Compose reports that
  the dependency failed or is unhealthy). The fixes:
  (a) put the old password back into `.env` (✅ keeps your data);
  (b) change the real password inside SQL Server: log in with the *old* password (SSMS, or sqlcmd through
  `docker compose exec db ...`), run `ALTER LOGIN sa WITH PASSWORD = '...'`, then update `.env` (✅ keeps your data);
  (c) `docker compose down -v` (❌ deletes all your data, then starts fresh with the new password).
- **5.2:** db is healthy (its own password is right) and web starts, but `Migrate()` logs in with the wrong
  password → SQL Server error **18456** (`Login failed for user 'sa'`) → web crashes and exits. The difference
  from 5.1: here the *app* fails; in 5.1 the *database's health* failed, so web never even started.
- **5.3:** `/healthz` → **503 Unhealthy** (the DB probe fails), and `/api/Distributor` → **500** with ProblemDetails.
  The logs show a `SqlException`: `db` can't be reached. About 20 seconds after `start db`, both work again
  **without restarting web**. Each request gets a connection from the pool, and once the database is back, new
  connections succeed. The app wasn't broken; its dependency was.
- **5.4:** web starts while SQL Server is still booting, so `Migrate()` can't connect (or the login fails during
  SQL Server's startup) and web crashes. Sometimes it succeeds by luck; that's the nature of a race. A band-aid
  is `restart: on-failure` (retry until it works). The real fix is the healthcheck plus `condition: service_healthy`.
- **5.5:** No! The connection string uses `db,1433`, which is the **container** port on the private network. The
  host mapping (`1434:1433`) only changes how *your PC* reaches the database (SSMS → `localhost,1434`). Traffic
  between containers never goes through the host port.
- **Interview corner:**
  1. `docker ps -a` (state, exit code, restart count) → `logs` (the error) → `inspect` (the config: env vars,
     mounts, health, OOMKilled) → `exec` (look inside, if possible). Then form a hypothesis, fix it and verify.
  2. `stop` sends SIGTERM (a polite "please shut down") and waits 10 seconds before sending SIGKILL. `kill` sends
     SIGKILL immediately, with no time to clean up.
  3. Startup order and readiness: the app starts before the database is ready (a race), or the connection string
     points to `localhost`. Check the healthchecks and the configuration.
  4. The database stores the password in its own data, on the volume. The env var only matters the first time the database is initialized.
  5. Safe: `container`, `image` and `builder` prune, and `system prune` without `--volumes`. Dangerous: anything
     that prunes volumes, because that's where database data lives.

---

## 📓 Session log

| Date | Stage | Notes / aha-moments |
|---|---|---|
| 2026-07-08 | 0 (in progress) | docker run = pull+create+start; container lives as long as its process; ps vs ps -a; Exited (0) = clean exit code. |
| 2026-07-13 | 0 (in progress) | learn-sql SQL Server container created (pull ≈1.5 GB, container only appears after pull completes). Password literally `<ZuraTest1>` with brackets — quotes protected `<>` from the shell. Guide rewritten for self-study (token saving); flags explained inline. Next: docker ps verify → logs ready-line → SSMS + LearnDB → weak-password drill → quiz. |
| 2026-07-14 | **0 — complete** ✅ | Stage 0 done on the 2nd PC (Windows 11); it was fun. Aha-moments: **image = class, container = instance** (one image → many containers; a container adds its own writable layer). **`docker run` always creates a NEW container** — to bring back a stopped one use **`docker start`**, never `run` (hit "image not found" from naming a container as an image, then a name-conflict on re-create). **Flags are per-subcommand:** `-a` = `--all` on `ps` but `--attach` on `run`/`start` (on `run`, `-a` even eats the next word as a stream name). **`-d`** = background; a returned container ID means "started", NOT "healthy". **`docker exec … bash`** needs the container *running* AND the image to *ship a shell* — fails on hello-world (`FROM scratch`) and chiseled. **Data in the writable layer survives stop/start but dies on `docker rm`** → the hook into Stage 1 (volumes). Quiz passed. |
| 2026-07-14 | **1 — complete** ✅ | Volumes. Core lesson: **the container writable layer is ephemeral (dies on `docker rm`); a volume is a separate object with its own lifecycle that survives it.** `-v learn-sql-data:/var/opt/mssql` mounts the volume over SQL Server's data dir, so `LearnDB` outlives the container — re-attach the same volume to a new container and the data reappears. `docker rm` never deletes a *named* volume (need `docker volume rm`). `docker rm -f` = SIGKILL-then-remove (works on a running container); plain `docker rm` refuses a running one. Quiz: Q1 (no `-v` → data lost) ✓; Q2 corrected — a volume doesn't "contain" the container FS, it's *separate* and mounted *into* the container. |
| 2026-07-16 | **2 — complete** ✅ | Naive Dockerfile, written by hand. Aha-moments: **a Dockerfile is instructions-only — no English words** (`FROM` takes exactly the image name; `FROM the .NET SDK image mcr...` = "requires one or three arguments"). **An image name is an address** (`registry / repo : tag`), not glued-together words. **`RUN` = build time, `ENTRYPOINT` = run time** — SDK base needed because compilers run in `RUN`. **Running an image = starting its ENTRYPOINT process**; a web server never exits, so the container "gives no answer" = it's serving (that's success, not a hang). Naive image **2.08 GB**. DB failure is **lazy** not boot-time: Production skips `Migrate()`, `/healthz` → **503** (DbContext probe can't reach LocalDB, which is Windows-only). **Layer** = filesystem diff from one Dockerfile line; image = stacked layers; each cached. Quiz: build-context and `.dockerignore` corrected (context = the source-folder tree sent to the engine, not dlls; `.dockerignore` shrinks that context), layer taught from scratch. Also (off-track): pinned transitive `Microsoft.OpenApi` 2.11.0 to clear GHSA-v5pm-xwqc-g5wc via `CentralPackageTransitivePinningEnabled`. |
| 2026-08-07 | 3 (started) | Two-stage Dockerfile drafted (commit `4cc73e1`): `sdk:10.0 AS build` → `dotnet publish /p:UseAppHost=false` → `aspnet:10.0-noble-chiseled` + `COPY --from=build`. Not yet built or measured. *(Row added retroactively on 2026-10-08, from git history.)* |
| 2026-08-13 | 2 (extra) | `.dockerignore` added and reviewed (`**/bin`, `**/obj`, `.git`, `.vs`, `CLAUDE*`, `.env`, `docs`). *(Row added retroactively on 2026-10-08.)* |
| 2026-10-08 | 3 (in progress) | **Guide v2** written (this file): concepts before commands, the "why" behind every step, ASCII diagrams, predict/expect boxes, interview corners, a Bug Museum and an answer key. While preparing it, a real bug was found in the current Dockerfile + spec combination. It became Stage 3 step 3.3 (a diagnosis exercise, explained in the answer key), and the spec and `CLAUDE-docker.md` were corrected. Also fixed a v1 mistake: "touching" a csproj doesn't break Docker's cache, because the cache compares contents. Next: 3.2 (build + measure). |
