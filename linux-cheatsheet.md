pwd                          # shows the folder I am in
ls                           # lists the files in this folder
ls -la                       # lists all files, including hidden ones, with details
ls -l                        # lists files with their permissions
cd linux-lab                 # goes into a folder
cd ..                        # goes back one folder
cd ~                         # goes to my home folder
mkdir linux-lab              # makes a new folder
touch a.txt b.txt c.txt      # makes empty files
cat output.txt               # shows what is inside a file
ls -l > output.txt           # saves the file list into a text file
chmod 600 a.txt              # only the owner can read and write
chmod 755 script.sh          # owner can read, write, and run; others can read and run
chmod +x script.sh           # makes a file runnable
cp a.txt b.txt               # copies a file
mv a.txt docs/               # moves a file into another folder
rm file.txt                  # deletes a file (there is no undo)
sudo apt update              # refreshes the list of available software
sudo apt install nmap        # installs a tool
dpkg -l | grep nmap          # checks whether a tool is installed
whoami                       # shows my username
uname -a                     # shows system details
history                      # shows the commands I typed before
man ls                       # shows the manual for ls (press q to quit)
clear                        # cleans the screen
ip a                         # shows my IP addresses
ifconfig                     # shows IP addresses (older command)
sudo dhclient eth0           # asks the network for an IP address
ping -c 4 192.168.56.102     # sends 4 test messages to another machine
nmap 192.168.56.102          # scans a machine for open ports
nmap -sV 192.168.56.102      # scans ports and shows the software versions
nc -lvnp 4444                # waits for a connection on port 4444
nc 127.0.0.1 4444            # connects to port 4444 on this same machine
sudo wireshark               # opens Wireshark to record network traffic
