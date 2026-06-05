# Compute Node Instructions

**Prerequisites**

1. Your private SSH key file. This file will allow you to authenticate through SSH and to connect to the remote compute node instance. You should have received a {username}.pem via DM on Mattermost.
2. Your server IP address.

## Compute resources

<aside>
⚠️ Local storage (e.g. `$HOME`) is not backed up, and cannot be accessed across nodes.

**THE LOCAL STORAGE MAY BE PERMANENTLY DELETED DUE TO NODE MAINTENANCE**. Store important project data in the EFS partition!
</aside>


| Category | Specification | Note |
| --- | --- | --- |
| CPU | 4 cores, 8 threads | Intel Cascade Lake 2.5-3.9 GHz |
| RAM | 32 GB  | DDR4 3200 MHz |
| GPU | T4 (16 GB) | 256-bit GDDR6, Nvidia TU104 |
| Default local storage | 500 GB | EBS limited to max 125 GB/s and 1000 IOPS |
| Shared NFS storage | Unlimited | EFS mounted at `/mnt/efs/dl_jrc/` |
|  |  |  |

## **Instructions**

There are 3 ways to connect to your server:

1. VSCode (the default, make sure this works for you)
    1. Pros
        1. A very professional way of interacting with code which will serve you well in the future
        2. Bells-and-whistles included, but also comes with a terminal for the more bare-bones stuff
    2. Cons
        1. Some setup required, and the errors are sometimes hidden from you
        2. It may be a bit of a learning curve it you’re used to another IDE
2. ssh (Extra challenge)
    1. Pros:
        1. Very basic. By default you just get a terminal. This can be very nice for debugging.
        2. Generic. Will be available by default on almost every compute cluster.
    2. Cons:
        1. Extra work to get anything other than terminal working. You will have to dive into port forwarding for most exercises, and will have extra difficulty running gui software.
        2. Different access instructions for mac/linux vs windows
3. Nomachine (emergency backup solution if none of the above works for you)
    1. Pros:
        1. You will have access to a regular desktop environment on your server.
        2. Gui software (browsers, napari, etc.) will work easily
    2. Cons:
        1. Some setup required
        2. Maybe slower and a bit laggy
        3. Probably not how you will interact with compute resources in the future

## VSCode

### Pre-requisites

Install [VSCode](https://code.visualstudio.com/download)!

Then, install the Remote-SSH extension by clicking on the symbol below in the left side-bar of your VS Code window: 

<img width="96" height="98" alt="image" src="https://github.com/user-attachments/assets/10b4dcee-9ab7-4c29-9c00-ddfb62b11d28" />

searching for `Remote-SSH`, finding the one made by Microsoft and clicking on Install.

This is how it should look like if you’ve installed the Remote-SSH extension correctly:

<img width="1920" height="150" alt="image" src="https://github.com/user-attachments/assets/53a24aaf-1e58-4ad0-9678-7eea645af0c6" />


### Connecting to your machine

Open the command palette (command + shift + P on a Mac, ctrl+shift+P otherwise) and type `connect` —> find `Remote-SSH: Connect to Host`. Alternatively, click on this symbol at the bottom left corner of your VS Code window: 

<img width="56" height="40" alt="image" src="https://github.com/user-attachments/assets/521e392f-dc2d-4f97-ae3f-7fd465c66c4e" />

Click on `Configure SSH Hosts...` and choose the default option (for example `/Users/yourname/.ssh/config`). This should open a file for you to edit: add your machine to this file. Below is an example of how to do this. Here our fake machine has IP address `0.0.0.0` and username `S-tx`. Change the IP address to your server address, the user to your username, and the location of the `IdentityFile` to point towards the PEM file on your machine!

```
Host 0.0.0.0
HostName 0.0.0.0
User S-tx
IdentityFile ~/.ssh/S-tx.pem  # Make sure your S-tx.pem is in the .ssh folder.
```

Make sure your pem key has reasonable permissions (`chmod 400 ~/.ssh/S-tx.pem` or edit properties to “read-only” on Windows).

Then go to `Connect to Host` again and click on your desired IP address. If it asks you to select the platform of the remote, pick “Linux”. It should open a New VS Code window and you should see the IP address that you wanted at the bottom left corner! If you don’t want to open a new window, you can choose `Connect current window to Host` instead.

### Once connected, do this!

In order to run the exercises, you will need to install two more extensions. Importantly, you need to install these **on the remote machine** and *not* directly on your laptop. Make sure to follow these instructed in the window connected to the remote machine (check the bottom left corner to make sure). There will be an `Install on Remote` button when you find these extensions.

You’ll want to install these two extensions: 

<img width="1920" height="150" alt="image" src="https://github.com/user-attachments/assets/f17838f8-e9f0-4321-8814-c65c3f46d6f0" />
<img width="1920" height="150" alt="image" src="https://github.com/user-attachments/assets/c7a5f73b-f7f9-46ff-8967-36b4826cafbe" />

### Disable Copilot

Click on this icon in the bottom-right part of the window:

<img width="55" height="53" alt="Captura de pantalla 2026-06-04 a les 11 45 12" src="https://github.com/user-attachments/assets/5bebe5ee-5d9f-4aec-a400-1857a5e2b6c2" />

Then click on the "Inline suggestions" arrow (if not unrolled already) and make sure that both `Ghost text suggestions` and `Next edit suggestions` are deactivated.

## SSH

You need to change the permissions on your key file so that others cannot read your secret. If you see something this while trying to connect:

```
@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@

@    	WARNING: UNPROTECTED PRIVATE KEY FILE!     	@

@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@@

Permissions 0664 for 'xxx/xxx.pem' are too open.

It is required that your private key files are NOT accessible by others.

This private key will be ignored.
```

The fix is:

```bash
sudo chmod 400 /path/to/my/key.pem

ssh -i "path/to/my/key.pem" user@server
```

## NoMachine

1. download nomachine here: https://www.nomachine.com/download
2. Open nomachine and click the "Add" button with a green plus.
3. enter the server address in host, leave port 4000 and protocol as NX. Feel free to enter any name you would like.
4. Click on the configuration tab on the left.
5. Choose "Use key-based authentication with a key you provide" and hit the "Modify" button.
6. Provide the path to your ssh key .pem file.
7. Finally hit connect (or Add).
8. If you are asked to create a desktop, click yes.
9. You should then see a time and date, hitting enter should let you enter your username and access the desktop. The first login may be slow.
10. If you see someone else’s leftover desktop, logout in the power menu and login again. This is because only one NX server can be running at a time.

## Git

Clone the course exercise repository on the remote machine’s terminal:

```bash
git clone https://github.com/dl-janelia/DL-Janelia-2026.git
```

Initialize submodules:

```bash
cd $HOME/DL-Janelia-2026 # the cloned repo directory
git pull
git submodule update --init
```

At the beginning of each exercise you will have to run

```bash
cd $HOME/DL-Janelia-2026 # or cd to wherever you cloned the repo to
git pull
git submodule update --init <path_of_current_exercise>
```

### Extras

NOT NEEDED FOR EXERCISES

Jupyter lab (for NoMachine)

Install Jupyter in the base conda environment:

```bash
pip install jupyter
```

Just run `jupyter lab`, it should provide you with a link that will open up a browser.

Jupyter lab (for ssh users):

jupyter lab --no-browser --ip 0.0.0.0 --port {port}

Any port in the range 8888-9888 should work. You can then access your notebook from your desktop via browser at url “{machine}:{port}/{token}” , machine is the public domain name i.e. "ec2-....us-east-2.compute.amazonaws.com", and the tgitoken is provided in the command line when you run jupyter lab.

Alternatively you can also provide the port forwarding flag when you ssh into the machine,

ssh -L {port}:localhost:{port} -i "path/to/key.pem" {user}@{server}

If you do this and then run

```bash
jupyter lab --no-browser --ip 0.0.0.0 --port {port}
```

you will have access to the jupyter lab at url “localhost:{port}/{token}”