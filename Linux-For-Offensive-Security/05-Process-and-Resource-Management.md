#  Process, Service, & Resource Management ⚙️

As a penetration tester, enumeration is 90% of the work. You need to know exactly what is running on the system to identify potential exploits, backdoors, or defensive monitoring tools.

---

## 1. The Core Lifecycle Concepts

### A. Process
The basic unit of execution. A program currently running in the system memory. 
* Every process has a unique **PID** (Process ID).
* **PPID** (Parent Process ID): The ID of the process that launched it. If the parent dies, the child process is often terminated or re-parented to `systemd` (PID 1).

### B. Daemon
A background process that is not attached to any terminal (no user interface).
* They typically start at boot and run until shutdown.
* You can identify them by the 'd' suffix (e.g., `sshd`, `httpd`, `mysqld`).
* They wait for events (like an incoming SSH connection) to trigger their function.

### C. Service
A management wrapper for daemons. It is a high-level configuration that ensures a daemon starts correctly, has the right dependencies, and restarts if it crashes.

---

## 2. Process Enumeration Commands

### `ps` (Process Status)
* `ps aux`: The most important command for a VAPT professional.
  * `a`: All users.
  * `u`: Detailed user/owner info.
  * `x`: Background processes (not attached to a terminal).
> **💡 VAPT Note:** Look for processes running as root that shouldn't be, or commands in the COMMAND column that contain cleartext passwords (e.g., a script running with mysql credentials).

### `top` / `htop`
* Provides a real-time, interactive view of CPU/RAM consumption.
* Great for spotting cryptominers or heavy-duty security monitoring tools (like SIEM agents) that might be tracking your activity.

---

## 3. Service Management (`systemctl` & `service`)

Modern Linux distributions use `systemd` to manage services. As a pentester, you need to know how to start your own services (like apache2 for hosting payloads) or stop defensive services.

### A. `systemctl` (Modern Way)
* **Check Status:** `sudo systemctl status <service_name>` (e.g., `systemctl status ssh`)
* **Start a Service:** `sudo systemctl start <service_name>`
* **Stop a Service:** `sudo systemctl stop <service_name>`
* **Restart a Service:** `sudo systemctl restart <service_name>`
* **Enable (Start at Boot):** `sudo systemctl enable <service_name>`
* **Disable (Don't start at Boot):** `sudo systemctl disable <service_name>`
* **List all running services:** `systemctl list-units --type=service --state=running`

### B. `service` (Legacy/SysVinit Way)
Older systems or specific containers might still rely on the legacy command.
* **Format:** `sudo service <service_name> <action>`
* **Example:** `sudo service apache2 start`

---

## 4. Managing Jobs (Control & Backgrounding)

If you have a terminal session (shell), you don't want your tools (like a netcat listener) to lock it up.

* **`&` (Backgrounding):** Run any command in the background. 
  * `python3 -m http.server 80 &`
* **`CTRL + Z`:** Suspend a foreground process (pauses it).
* **`bg`:** Resume a suspended process in the background.
* **`fg`:** Bring a background process to the foreground.
* **`jobs`:** List all background tasks currently running in your shell.
* **`nohup`:** Prevents a process from dying when you close your SSH/Shell session.
  * `nohup ./backdoor.sh &`

---

## 5. Controlling Processes (The Kill Command)

When you need to stop a process, you send a signal.

* **`kill <PID>` (Signal 15 - SIGTERM):** A polite request to shut down. The application can save data before exiting.
* **`kill -9 <PID>` (Signal 9 - SIGKILL):** The "Assassin." Forces an immediate exit. Used when a process is frozen or refuses to stop.
* **`killall <name>`:** Stops all processes matching the name (e.g., `killall apache2`).

---

## 6. Priority Management (The Niceness Value)

Linux handles multitasking by assigning a "Niceness" value (-20 to +19).

* **-20 (Highest Priority):** Egoistic; takes all CPU power.
* **19 (Lowest Priority):** Polite; waits for others.
* **`nice`:** Set priority when starting a new process.
  * `nice -n -10 ./heavy_script.sh`
* **`renice`:** Change the priority of a process that is already running.
  * `renice -n 10 -p <PID>`

---

## 7. Cronjobs: The Persistence Mechanism 🕒

Cronjobs are tasks scheduled to run automatically at specific times. 

### The Files:
* **System-wide:** `/etc/crontab`
* **User-specific:** `crontab -l`

### The Format: 
`Minute Hour Day Month DayOfWeek Command`

### VAPT Perspective:
If you find a script running via cron as root, and you have write access to it, you can overwrite the script with your own code (e.g., a reverse shell payload). When the cronjob triggers, your code will execute with root privileges (Privilege Escalation).

### Check for Crons: 

``` bash
cat /etc/crontab
ls -la /etc/cron.*
crontab -l
```


---
