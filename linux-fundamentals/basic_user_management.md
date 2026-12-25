# BASIC USER MANAGEMENT
Linux allows us to create and manage users very simply.
We can:
- create new users
- give them passwords
- elevate their authorizations
- delete users
- lock users
- etc.

## 1. USEFULL COMMANDS

### Creating users
```bash
sudo useradd Morbius
```
This will add a new user called Morbius.
We use the `-m` flag to give a home directory to the new user.

We can also check if the user has been successfully created in the `/etc/passwd` file, where all the users are listed with their related information.
So, we can run fir example
```bash
grep -w 'Morbius' /etc/passwd
Morbius:x:1001:1002::/home/Morbius:/bin/sh
```
### Editing user's home directory
```bash
sudo usermod -d /home/Multiverse Morbius
```
### Editing user's default shell
```bash
sudo usermod -s /bin/bash Morbius
```
### Editing user's password
```bash
sudo passwd Morbius
```
Then, we'll have to insert and confirm the password.
The user's passwords are all stored in the `/etc/shadow` file and they're encrypted.
### Adding a user to a group
Here, we'll try to add the user to the `sudo` group, which will elevate his authorizations over the system.
The user will be able to perform certain tasks using his own password for example.
```bash
sudo usermod -aG sudo Morbius
```
We can check that with 
```bash
groups Morbius
```
To switch between users account, we use the command `su`
```bash
su Morbius
```
This will open the default user's shell.
We can check the current user with `whoami`

### Locking a user's password
When a user's password is locked, he can't use it to connect to his account. 
Therefore, the user is also locked.
We use the command
```bash
sudo passwd -l Morbius
```
To unlock the user, we use the `-u` flag.

### Deleting a user
To delete a user, we use the command
```bash
sudo userdel Morbius
```
To delete the user's home directory, we add the `-r` flag.

## 2. Practical Experiment
### In the Labex lab 
I created two new users Joker and Batman
Batman has a default home directory /home/gotham
Then, I had to set their default shells and delete them.

### On my local computer
I created a new user Morbius,
I added him to the `sudo` group.
I switched to this account, then I tried to open the `/etc/shadow` file
It didn't require the root password, but the Morbius' password.
And at last, I deleted that user. 