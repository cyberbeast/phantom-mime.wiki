Pygame applications are GUI applications and therefore require Graphical Interfaces to run. In case you are running the applications from a headless server or even a local command line terminal, you will need to follow the steps below to get the application working seamlessly.

## Local Machines

1. The only requirement is to have an X Server set up. For Windows, you can install 3rd party applications like Cygwin, or [XMing](https://sourceforge.net/projects/xming/files/latest/download) to fulfill this requirement. For MacOs, you might need to install *xorg*. For most Linux distributions, you should have an in-built X Server. 

## Remote Machines

1. The only requirement is to have an X Server set up. For Windows, you can install 3rd party applications like Cygwin, or [XMing](https://sourceforge.net/projects/xming/files/latest/download) to fulfill this requirement. For MacOs, you might need to install *xorg*. For most Linux distributions, you should have an in-built X Server. 

2. Next, you would need to set up X11 forwarding to your remote machine from your local machine. To do so, ensure the following:

    ### Client
    * In `/etc/ssh/sshd_config` make sure the lines shown below exist and are uncommented:  

    ```
    X11Forwarding yes
    X11DisplayOffset 10
    ```
    It may be that the former of the two lines may be `X11Forwarding no`, in which case simply change that to `X11Forwarding yes`

    * Make sure the **DISPLAY** environment is set. You can do so by running the following command: `export DISPLAY=localhost:0.0`. This tells applications to connect to the X server using a unix domain socket which is generally to be found on Linux in `/tmp/.X11-unix/X0` (though see below about the abstract namespace on recent Linux).
   
    * Finally, connect via ssh to the remote machine using the -X to allow X11 forwarding for that specific connection. Alternatively, you can set up X11 forwarding for specific connections in your `/etc/ssh/ssh_config` file as show below:

    ```
    Host <host_identifier>
        ForwardX11 yes
    ```

    If you *trust* the remote machine you are connecting to, you can even use the -Y flag for that connection instead of the -X flag. Similarly, to set up trusted X11 forwarding for specific connections, modify your `/etc/
ssh/ssh_config` file as shown below:

    ```
    Host <host_identifier>
        ForwardX11Trusted yes
    ```

    ### Server
    
    * In `/etc/ssh/sshd_config` make sure the lines shown below exist and are uncommented:  

    ```
    X11Forwarding yes
    X11DisplayOffset 10
    ```
    It may be that the former of the two lines may be `X11Forwarding no`, in which case simply change that to `X11Forwarding yes`

    * You do not need to set any environment variables on the server. **DISPLAY** and **XAUTHORITY** will automatically be set to their proper values. If you run ssh and **DISPLAY** is not set, it means ssh is not forwarding the X11 connection.
 
      When you ssh to machine *remotemachine*, `sshd` on *remotemachine* sets **DISPLAY** to `localhost:10` (for instance), which this time means that X connections are do be done over TCP to port 6010 (=6000 + 10) of machine localhost. `sshd` on *remotemachine* listens for connections on there and forwards any incoming connection to the ssh client. The ssh client then tries to connect to `/tmp/.X11-unix/X0` to contact your X server.

    * The xauth program must be installed. If there are any X11 programs there, it's very likely that xauth will be there. Run `which xauth` to check if it is installed (should return the path to the application if it is, blank otherwise). If it is not installed, simply run `sudo apt-get install xauth`.

Finally, to test if you can run GUI applications successfully, run `xeyes`. Run `sudo apt-get install x11-apps` if *xeyes* is not installed. If *xeyes* runs successfully, you can run Pygame applications successfully too!

**NOTE:** If you are running your remote machine on Google Cloud Compute using the `gcloud` tool, use the --ssh-flag='<flags>' to pass the -X or -Y flags. Additionally, use the -v ssh flag to see what is happening under the hood during the ssh connection. If the X11 forwarding is successful, you should see something like `Requesting X11 forwarding ..` in the debug messages.
