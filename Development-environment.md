To develop new tasks, one way to do it is running the OBS appliance in a virtual machine. To accomplish that you need to:

1. Download a virtual disk for your preferred emulation system (VirtualBox, VMWare or Qemu) and follow the instructions to get it up and running https://openbuildservice.org/download/other/

2. Login as root and enable and start the ssh service via `systemctl enable` and `systemctl start`

3 Configure port forward from guest (port 22) to a local port on your host (i.e 2222)

4. Login via ssh as root into your VM: I.e `ssh -p 2222 root@127.0.0.1`

5. Configure authentication via pubkey, adding your ssh public key to your VM `/root/.ssh/authorized_keys`

6. Login via mina using `DOMAIN=127.0.0.1 SSH_PORT=2222 mina ssh`

7. mina -T to see more options