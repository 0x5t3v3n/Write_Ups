# TryHackMe AoC 2026 Day 4: Linux CLI - Home Alone

**Platform:** TryHackMe | **Event:** Advent of Cyber 2026, Day 4 | **Topic:** Linux command line basics

![The lab machine is ready](images/01_vm_ready.png)

## Overview

Day 4 is about the Linux command line. This one needs a VM.

![The terminal on ECTO1-WEB](images/02_terminal_start.png)

## Looking around

`pwd` stands for print working directory. It tells you where you currently are.

`ls` lists the contents of the directory.

![pwd and ls](images/03_pwd_ls.png)

I also ran `ls` with two flags:

- `ls -a` includes all the hidden files, which is anything beginning with a `.`
- `ls -l` gives a more detailed view.

![ls -a and ls -l](images/04_ls_a_l.png)

## Checking out the machine

### whoami and hostname

`whoami` shows which user you're logged in as, which helps on a machine you didn't set up yourself. `hostname` does that for the machine itself and prints its name on the network.

On most Linux systems, the prompt looks like `[username@hostname directory]$` by default. There are variations, and you can customize it.

![whoami and hostname](images/05_whoami_hostname.png)

### uptime

`uptime` shows how long the system has been running since it last booted, how many users are logged in, and how busy it is. If the default output looks a bit cryptic, `-p` ("pretty") gives a plain English version.

![uptime](images/06_uptime.png)

![uptime -p](images/07_uptime_p.png)

### cat

`cat` (short for "concatenate") prints the whole contents of a file to the terminal. It's the simplest way to read a short file, and it does the job here. For longer files, something like `less` lets you scroll.

![cat notes.txt](images/08_cat_notes.png)

### lsb_release

`lsb_release -a` prints details about the Linux distribution that's installed, so you can quickly check what you're working with. The `-a` flag means "show all available info".

![lsb_release -a](images/09_lsb_release.png)

### free and df

`free` shows memory (RAM) usage and `df` shows disk usage. By default both print raw numbers that are hard to read at a glance. Adding `-h` ("human-readable") to either one gives friendlier units like MB and GB.

![free and df](images/10_free_df.png)

### systemctl

`systemctl status <service>` shows whether a background service is running, and since when. If the output drops you into a scrollable view instead of back to your prompt, press `q` to get out. Running `systemctl status` with nothing after it shows the overall status of the system.

![systemctl status](images/11_systemctl_status.png)

The service is the Apache2 HTTP web server.

![systemctl status apache2](images/12_systemctl_apache2.png)

## Finding the ghost

![Finding the Ghost](images/13_finding_the_ghost.png)

`cd` moves you to a different directory. The default folder for Apache's web content is `/var/www/`.

1. I moved into the directory with `cd`.
2. I ran `ls` to list what's in it.
3. I moved into `ecto1/` with `cd`.
4. I ran `ls` again to show what's inside.

![Moving into /var/www/ecto1](images/14_var_www.png)

## Reading the script

Bash scripts are text files containing commands, like the ones used in this room. They have the `.sh` file extension (text files are `.txt`, Python is `.py`, and so on). Some terminals show them in green by default.

The pipe character `|` combines two or more commands: the output of the first becomes the input of the second, and so on down the line. Here the output of `cat` is piped into `less`, so you can scroll up and down with the arrow keys. Press `q` to exit.

The first one is just `cat call-ecto1.sh`.

![cat call-ecto1.sh](images/15_cat_script.png)

The second one is `cat call-ecto1.sh | less`.

![cat call-ecto1.sh piped into less](images/16_cat_less.png)

You can tell you've moved into the file because the top of the screen shows the beginning of the script, and at the bottom you can see the `:`. I can hit the Down Arrow to move farther down, reading the script as I go. Hitting `q` gets me out of it.

The flag is shown in the script.

![End of the room](images/17_room_end.png)
