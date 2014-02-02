Kickstart is used to start the installation/build of E.F.A.

1. Download an Centos 6.5 netinstall boot cd (http://ftp.nluug.nl/ftp/pub/os/Linux/distr/CentOS/6.5/isos/x86_64/CentOS-6.5-x86_64-netinstall.iso)
2. bootup the system from the netinstall boot cd
3. At the 'Welcome to CentOS (grub) screen press 'tab' to edit the boot line.
4. append the following to the existing line: `ks=http://dl.efa-project.org/build/3.0.0.1/ks.cfg`

(**note:** downloading the raw directly from github does not work, so the ks.cfg file is fetched every 10 minutes by dl.efa-project.org from github)