

### **Day 2 – APT Package Management**

**1. What is the difference between APT and DPKG?**

APT is a package management tool that downloads and installs packages along with their dependencies. DPKG is a low-level tool used to install, remove and manage Debian packages (`.deb` files).

**2. What is the difference between&#x20;**`apt update`**&#x20;and&#x20;**`apt upgrade`**?**

- `apt update` refreshes the package information from repositories.
- `apt upgrade` installs available updates for installed packages.

**3. What is the difference between&#x20;**`apt install`**&#x20;and&#x20;**`apt remove`**?**

- `apt install` installs a package.
- `apt remove` uninstalls a package but usually keeps its configuration files.

**4. What is the purpose of&#x20;**`apt show`**?**

It displays detailed information about a package, such as its version, size, dependencies and description.

**5. What information does&#x20;**`apt policy`**&#x20;provide?**

It shows the installed version, candidate version and available package sources.

**6. What is the difference between installed version and candidate version?**

The installed version is the version currently present on the system. The candidate version is the version APT proposes to install or upgrade to.

**7. What is the purpose of&#x20;**`dpkg -L`**?**

It lists all files installed by a particular package.

**8. What is the purpose of&#x20;**`dpkg -S`**?**

It identifies which installed package owns a particular file.

**9. How can you find which package provides a particular command?**

First, find the command's location using `which command_name`. Then use `dpkg -S` with that file path to identify its package.

**10. What is the difference between&#x20;**`apt remove`**&#x20;and&#x20;**`apt purge`**?**

- `apt remove` removes the package but keeps its configuration files.
- `apt purge` removes the package along with its system configuration files.

**11. What happens if you try to install an already-installed package?**

APT generally reports that the package is already at its newest version and does not reinstall it if no update is available.

**12. How do you check whether a package is completely installed?**

Use:

```
dpkg -s package_name
```

Check the output for:

```
Status: install ok installed
```

