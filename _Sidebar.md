-   [Introduction](#introduction)
    -   [Examining the Packages in the SPECS Directory on
        Github](#examining-the-packages-in-the-specs-directory-on-github)
    -   [Looking at the Differences Between the Minimal and the Full
        Version](#looking-at-the-differences-between-the-minimal-and-the-full-version)
    -   [The Root Account and the `sudo` and `su`
        Commands](#the-root-account-and-the-sudo-and-su-commands)
-   [Quick Start](#quick-start)
    -   [Obtaining the ISO from Bintray and Creating a Photon OS VM
        in VMware
        Workstation](#obtaining-the-iso-from-bintray-and-creating-a-photon-os-vm-in-vmware-workstation)
    -   [Installing the OVA for the Minimal Version in
        vSphere](#installing-the-ova-for-the-minimal-version-in-vsphere)
    -   [Rapidly Deploying the Photon OS OVA in VMware Workstation
        12
        Pro](#rapidly-deploying-the-photon-os-ova-in-vmware-workstation-12-pro)
    -   [Root Password Rules](#root-password-rules)
    -   [Permitting Root Login with
        SSH](#permitting-root-login-with-ssh)
    -   [Deploying Photon OS on a Mac with
        AppCatalyst](#deploying-photon-os-on-a-mac-with-appcatalyst)
    -   [PXE Boot](#pxe-boot)
    -   [Kickstart](#kickstart)
    -   [Checking the Version and Build
        Number](#checking-the-version-and-build-number)
-   [Tiny DNF for Package
    Management](#tiny-dnf-for-package-management)
    -   [Configuration Files and
        Repositories](#configuration-files-and-repositories)
    -   [Options for Commands](#options-for-commands)
    -   [Commands](#commands)
    -   [Adding a New Repository](#adding-a-new-repository)
    -   [Adding the Dev Repository to Get New Packages from the
        GitHub Dev
        Branch](#adding-the-dev-repository-to-get-new-packages-from-the-github-dev-branch)
-   [Managing Services with
    systemd](#managing-services-with-systemd)
    -   [Viewing Services](#viewing-services)
    -   [Controlling Services](#controlling-services)
    -   [Creating a Startup Service](#creating-a-startup-service)
    -   [Disabling the Photon OS
        httpd.service](#disabling-the-photon-os-httpd.service)
    -   [Auditing System Events with
        auditd](#auditing-system-events-with-auditd)
    -   [Analyzing systemd Logs with
        journalctl](#analyzing-systemd-logs-with-journalctl)
    -   [Migrating Scripts to
        systemd](#migrating-scripts-to-systemd)
-   [Managing the Network
    Configuration](#managing-the-network-configuration)
    -   [Use `ip` and `ss` Commands Instead of `ifconfig` and
        `netstat`](#use-ip-and-ss-commands-instead-of-ifconfig-and-netstat)
    -   [Configuring Network
        Interfaces](#configuring-network-interfaces)
    -   [Setting a Static IP Address](#setting-a-static-ip-address)
    -   [Turning Off DHCP](#turning-off-dhcp)
    -   [Adding a DNS Server](#adding-a-dns-server)
    -   [Setting Up Networking for Multiple
        NICs](#setting-up-networking-for-multiple-nics)
    -   [Combining DHCP and Static IP Addresses with IPv4 and
        IPv6](#combining-dhcp-and-static-ip-addresses-with-ipv4-and-ipv6)
    -   [Clearing the Machine ID of a Cloned Instance for
        DHCP](#clearing-the-machine-id-of-a-cloned-instance-for-dhcp)
    -   [Using Predictable Network Interface
        Names](#using-predictable-network-interface-names)
    -   [Inspecting the Status of Network Links with
        `networkctl`](#inspecting-the-status-of-network-links-with-networkctl)
    -   [Turning on Network
        Debugging](#turning-on-network-debugging)
    -   [Mounting a Network File
        System](#mounting-a-network-file-system)
    -   [Installing the Packages for tcpdump and netcat with
        tdnf](#installing-the-packages-for-tcpdump-and-netcat-with-tdnf)
-   [Cloud-Init on Photon OS](#cloud-init-on-photon-os)
    -   [Creating a Stand-Alone Photon Machine with
        cloud-init](#creating-a-stand-alone-photon-machine-with-cloud-init)
    -   [Customizing a Photon OS Machine on
        EC2](#customizing-a-photon-os-machine-on-ec2)
    -   [Running a Photon OS Machine on
        GCE](#running-a-photon-os-machine-on-gce)
-   [Docker Containers](#docker-containers)
-   [Kubernetes](#kubernetes)
-   [RPM-OSTree](#rpm-ostree)
-   [Installing Sendmail](#installing-sendmail)
    -   [Fixing Sendmail If Installed Before an FQDN Was
        Set](#fixing-sendmail-if-installed-before-an-fqdn-was-set)
-   [Changing the Locale](#changing-the-locale)
-   [The Default Security Policy of Photon
    OS](#the-default-security-policy-of-photon-os)
    -   [Default Firewall Settings](#default-firewall-settings)
    -   [Default Permissions and
        umask](#default-permissions-and-umask)
-   [Disabling TLS 1.0 to Improve Transport Layer
    Security](#disabling-tls-1.0-to-improve-transport-layer-security)
-   [Working with Repositories and
    Packages](#working-with-repositories-and-packages)
    -   [Photon OS Package
        Repositories](#photon-os-package-repositories)
    -   [Examining Signed Packages](#examining-signed-packages)
    -   [Building a Package from a Source
        RPM](#building-a-package-from-a-source-rpm)
    -   [Compiling C++ Code on the Minimal Version of Photon
        OS](#compiling-c-code-on-the-minimal-version-of-photon-os)
-   [References](#references)
