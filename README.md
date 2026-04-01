# Podman-Containerized-Web-Stack-with-LVM-Integration

A hands-on project demonstrating the deployment of a containerized Nginx web server on **RHEL 9** using **Podman**. This project specifically focuses on the synergy between enterprise storage management (**LVM**) and container persistence, while maintaining strict **SELinux** security standards.

## 🚀 Overview

This project serves as a transition from traditional Linux System Administration to Container Orchestration. It moves beyond simple "Hello World" containers by implementing professional logging strategies and automated image building.

### Key Features
* **Engine:** Rootless Podman (Daemonless & Secure).
* **OS:** Red Hat Enterprise Linux (RHEL) 9.
* **Storage:** LVM (Logical Volume Manager) backed persistence.
* **Security:** SELinux-aware volume mounting using `:Z` flags.
* **Build:** Custom Image creation via `Containerfile`.

---

## 🛠️ Technical Architecture



1.  **Physical Layer**: Hardware Disks (`/dev/sdc`).
2.  **LVM Layer**: Volume Group (`vg_test`) -> Logical Volume (`lv_container_logs`).
3.  **Host Layer**: XFS Filesystem mounted at `/var/log/container_nginx`.
4.  **Container Layer**: Podman mapping Host Logs to Nginx internal logs.
