# Welcome to the Starting-Point wiki!

### About this challenge

Learning Outcomes
In the first tier, you will gain essential skills in the world of cybersecurity pen-testing. You'll start by learning how to connect to various services, such as FTP, SMB, Telnet, Rsync, and RDP anonymously. Next, you'll discover the power of Nmap, a valuable tool for identifying open ports on target systems, allowing you to assess their vulnerabilities. Lastly, you'll explore connecting to a MongoDB server, adding a valuable layer to your penetration testing knowledge. This tier will lay a strong foundation for your journey into the realm of cybersecurity.

Learn how to connect FTP, SMB, Telnet, Rsync and RDP anonymously.

Learn how to use Nmap to identify open ports.

Learn how to connect to a MongoDB server.


***
### Step by step 

First, please decide what you want to use, pwnbox or openvpn.
I myself prefer to use OpenVPN because it is unlimited. If you want to use OpenVPN, please follow these steps:

If OpenVPN is not installed, please follow the instructions below.
   
This is for Debian and its derivatives

> sudo apt update -y

> sudo apt install openvpn

if you are using fedora or blackarch use the command below

Fedora
> sudo dnf install openvpn

BlackArch
> sudo pacman -S openvpn

If you type the command openvpn --version, if it is installed, the version will appear

okay, next, please download the ovpn file at hackthebox lab starting point

![Screenshot 2024-10-23 001800](https://github.com/user-attachments/assets/0e5b0106-41e7-405e-be3c-e351fa93ee2c)

if you have downloaded it please connect by means

> sudo openvpn --config (your file openvpn)

if successful the meal will appear

![Screenshot 2024-10-23 004408](https://github.com/user-attachments/assets/0068fff5-36dd-4d4b-9216-a2379a658383)
***
### The Taks

Now everyone just has to answer the existing questions

Task 1

What does the acronym VM stand for? 
> Virtual Machine

Task 2

What tool do we use to interact with the operating system in order to issue commands via the command line, such as the one to start our VPN connection? It's also known as a console or shell.
> Terminal

Task 3

What service do we use to form our VPN connection into HTB labs?
> openvpn

Task 4

What tool do we use to test our connection to the target with an ICMP echo request?
> ping

Task 5

What is the name of the most common tool for finding open ports on a target?
> nmap

Task 6

What service do we identify on port 23/tcp during our scans?
> telnet

Task 7

What username is able to log into the target over telnet with a blank password?
> root

Submit root flag


First scan the target using nmap


![image](https://github.com/user-attachments/assets/730ca585-bf97-4c66-a6fd-e99a625dc0ec)


After the scan is complete, open target ports will appear


![image](https://github.com/user-attachments/assets/8b25fc2f-89f1-4bc3-83f4-411d6ab5b024)
we can see the image above below the target using telnet as service and port 23/tcp

now let's try connecting to the targeter telnet server with
> telnet (IP Target)


After we connect to the target server a login menu will appear

Don't confuse the user because in the task there is an answer to enter with the root user then enter
there is no password so when you press enter you have entered the target server

![image](https://github.com/user-attachments/assets/1ec1e808-3367-46c4-93b2-e33314649711)


After successfully logging in, please type ls to see all the files in our current directory
![image](https://github.com/user-attachments/assets/f6a48af7-f654-4075-a658-aacf9bda86a7)



then we find a file that says flag.txt please use cat, nano or vim everything is the same but I recommend using cat so it can appear


![Screenshot 2024-10-23 011617](https://github.com/user-attachments/assets/134b7bde-edbf-4fb8-bf8b-1070b32e973f)

yeah we got the flag, please try it yourself 

happy hacking :)







