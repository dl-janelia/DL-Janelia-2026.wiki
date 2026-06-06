# NoMachine Setup

For some exercises we will need to view some data on our virtual machines. To do this we'll be using NoMachine, which let's you open a desktop environment on your virtual machines and interact with it. To use it first install Nomachine on your local computer:

1. Download NoMachine from [here](https://www.nomachine.com/)
2. Install it on your computer

To set up the connection to your virtual machine you first have to open nomachine and add a new connection:
![alt text](nomachine_01.png)

Then we will choose a name (any name will work) and configure the connection by changing the host to **localhost** and the port to **5030**:

![alt text](nomachine_02.png)

To be able to connect we again will have to use our ssh key. **Make sure you tick the box Use key-based authentification with a key you provide**. Then you click **modify** and add the path to your **ssh key** (if in doubt open your vscode connection config and copy the path from there).:

![alt text](nomachine_03.png)

Now you are **almost** done with the NoMachine setup. Lastly, you will go to your virtual machine using VSCode and open a terminal (if it is not open already). Click on the tab that manages ports:

![alt text](nomachine_04.png)

**Add a new port** and set it to **4000**. Then right click on the **Forwarded Address** and **Change Local Address Port**. Change it to **5030**:

![alt text](nomachine_05.png)

Your final port should look something like this:

![alt text](nomachine_06.png)
<img width="844" height="550" alt="nomachine_03" src="https://github.com/user-attachments/assets/c83ce287-2db7-4105-a120-a52013419c23" />
<img width="1919" height="1152" alt="nomachine_04" src="https://github.com/user-attachments/assets/352088dd-01ce-4ab8-ac5c-64b73fa82e96" />
<img width="1917" height="1152" alt="nomachine_05" src="https://github.com/user-attachments/assets/f9a7d29f-e881-4ec5-af6d-89715ec3a228" />
<img width="1919" height="1151" alt="nomachine_06" src="https://github.com/user-attachments/assets/528bb5e7-7412-4c10-9d46-8e4af7574e4a" />
<img width="848" height="555" alt="nomachine_01" src="https://github.com/user-attachments/assets/dc2ee845-5c82-4caf-aed1-305e2d4ffda3" />
<img width="844" height="554" alt="nomachine_02" src="https://github.com/user-attachments/assets/a082cd4b-75c6-4ef7-bd75-ef9213918b7b" />
