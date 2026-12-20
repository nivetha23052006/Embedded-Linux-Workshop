### **Day 3 – Service Management: Questions and Answers**

**1. What is the difference between&#x20;**`systemctl start`**&#x20;and&#x20;**`systemctl enable`**?**

`systemctl start` starts a service immediately. `systemctl enable` configures the service to start automatically during system boot.

**2. What is the difference between&#x20;**`disable`**&#x20;and&#x20;**`disable --now`**?**

`disable` prevents a service from starting automatically at boot but does not stop it immediately. `disable --now` disables the service and stops it immediately.

**3. What is the difference between&#x20;**`systemctl`**&#x20;and&#x20;**`systemctl --user`**?**

`systemctl` manages system-wide services, while `systemctl --user` manages services belonging to the current user.

**4. How do you list all running services?**

Use:

```
systemctl list-units --type=service --state=running
```

**5. How do you list failed services?**

Use:

```
systemctl --failed
```

**6. What is the difference between&#x20;**`ss`**&#x20;and&#x20;**`nmap`**?**

`ss` displays network sockets and listening ports on the local system. `nmap` scans hosts and ports to identify available network services.

**7. What is a listening port?**

A listening port is a network port waiting for incoming connection requests.

**8. What is the purpose of CUPS?**

CUPS (Common UNIX Printing System) manages printers and printing jobs in Linux and other UNIX-like systems.

**9. What is the difference between&#x20;**`cron`**&#x20;and&#x20;**`atd`**?**

`cron` runs scheduled tasks repeatedly at specified times. `atd` runs a task once at a specified future time.

**10. How do you check whether a service is enabled?**

Use:

```
systemctl is-enabled service_name
```

**11. How do you identify which process is using a port?**

Use:

```
sudo ss -tulnp
```

The `-p` option displays process information when available.

**12. Why should you check dependencies before disabling a service?**

Because other services or system functions may depend on it. Disabling it could cause important features to stop working.

