# pyGit

A miniature distributed version control system inspired by Git, implemented in Python for educational and architectural understanding.

---

# Overview

pyGit recreates the core internal concepts of Git including:

- Blob objects
- Tree objects
- Commit objects
- SHA-1 content-addressed storage
- Branching
- Merging
- Checkout
- Repository synchronization
- Clone / Push / Pull / Fetch
- Garbage collection
- Embedded deployment integration using Raspberry Pi Pico W

The project was developed to deeply understand how Git works behind the scenes rather than simply using Git commands.

---

# Features

## Repository Management

- Initialize repositories
- HEAD and reference management
- Detached HEAD state support

## Object Storage

- Blob objects
- Tree objects
- Commit objects
- SHA-1 hashing
- Immutable object database
- zlib compression

## Version Control Operations

- Add files
- Commit changes
- View commit logs
- Create branches
- Switch branches
- Merge branches
- Restore files
- Remove files
- Status checking
- Diff support

## Distributed Synchronization

- Clone repositories
- Push changes
- Pull changes
- Fetch remote updates
- Reachable object traversal

## Maintenance

- Reflog
- Garbage collection
- Reachability analysis

## Embedded Deployment

- Raspberry Pi Pico W integration
- Wireless snapshot deployment
- Lightweight embedded synchronization

---

# Project Architecture

```text
pyGit/
│
├── main.py
│
├── pygit/
│   ├── __init__.py
│   ├── repository.py
│   ├── objects.py
│   ├── refs.py
│   ├── index.py
│   ├── commits.py
│   ├── working_tree.py
│   ├── graph.py
│   ├── remote.py
│   ├── deploy.py
│   └── gc.py
```

---

# Installation

## Clone Repository

```bash
git clone https://github.com/Gautam2920/py-Git-Client
cd pyGit
```

## Install Dependencies

```bash
pip install pytest
```

---

# Usage

## Initialize Repository

```bash
python main.py init
```

## Create File

```bash
echo hello world > hello.txt
```

## Add File

```bash
python main.py add hello.txt
```

## Commit Changes

```bash
python main.py commit "first commit"
```

## View Logs

```bash
python main.py log
```

## Create Branch

```bash
python main.py branch feature
```

## Switch Branch

```bash
python main.py switch feature
```

## Merge Branch

```bash
python main.py merge main
```

---

# Distributed Operations

## Clone Repository

```bash
python main.py clone repoA repoB
```

## Push Changes

```bash
python main.py push repoA repoB
```

## Pull Changes

```bash
python main.py pull repoA repoB
```

---

# Raspberry Pi Pico W Integration

The Raspberry Pi Pico W acts as a lightweight deployment node.

The full pyGit engine runs on the main machine, while the Pico W:
- receives latest snapshot files
- handles wireless deployment
- stores deployed files
- acts as an embedded synchronization target

## Deploy Latest Snapshot

```bash
python main.py deploy <PICO_IP>
```

---

# Testing

Run automated tests using:

```bash
pytest
```

---

# Technologies Used

- Python 3
- MicroPython
- SHA-1 Hashing
- zlib Compression
- Socket Programming
- pytest
- Raspberry Pi Pico W

---

# Educational Goals

This project was created to understand:

- distributed systems
- Git internals
- immutable object storage
- content-addressed databases
- graph traversal
- repository synchronization
- embedded deployment systems

---

# Limitations

This project is educational and does not implement all advanced Git features such as:

- packfiles
- rebasing
- delta compression
- authentication
- advanced conflict resolution
- SSH/HTTP protocols

---

# Future Improvements

Possible future enhancements:

- packfile support
- HTTP/SSH networking
- authentication
- GUI interface
- conflict resolution
- OTA embedded deployment
- optimized synchronization

---

# Inspiration

Inspired by:
- Git internals
- Ben Hoyt's pygit article
- distributed version control systems
- embedded systems architecture
