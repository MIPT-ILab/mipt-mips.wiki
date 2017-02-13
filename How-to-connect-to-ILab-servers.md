|Note: MIPT-ILab server is no longer supported|
|:-----------------------------------------------------------------------------------------------------:|

### Introduction

[ILab](http://ilab.mipt.ru/) provides to the MIPT-MIPS project remote server. You can use it for code editing, compiling, testing, running. In fact, it is allowed to develop code on any other platform (for example, on Windows using MS Visual Studio), but you have to check that it is compiled and works correctly on iLab servers.

The most important feature of this server is GNU Assembler and Linker for MIPS instruction set that are installed there. They will be strongly needed for many further tasks.

|Note: if you have any problem with instructions written below ask the project owners by [this e-mail address](mailto:pavel.kryukov@phystech.edu)|
|:-----------------------------------------------------------------------------------------------------:|
___

### What is SSH

[SSH](http://en.wikipedia.org/wiki/Secure_Shell) is a secure variant of [Telnet](http://en.wikipedia.org/wiki/Telnet): a protocol for controlling a computer by another one though a network.

After you have connected via SSH, you may work on a remote server as if it is your local computer. To avoid mistakes, your shell will be named as server, for example:

`vasiliy.pupkin@machine.example.com:~/$`

Remember, that actually it is **not** your computer. Therefore can be no your favorite programs, no settings and no access to your files. You have to set them manually or copy from your PC (see below how to do it).
___

### Installing SSH

#### PuTTY

[PuTTY](http://en.wikipedia.org/wiki/PuTTY) is a tiny SSH client for Windows. It has both interfaces: GUI and console. It can be downloaded [here](http://the.earth.li/~sgtatham/putty/latest/x86/putty.exe)

We recommend to use PuTTY if you are a Windows user.

#### OpenSSH

[OpenSSH](http://en.wikipedia.org/wiki/OpenSSH) is CUI client for Linux and Windows. On Linux, it is usually preinstalled on most of distributives (check it by typing ` ssh --help`), if not, you may always downolad it:

* `sudo apt-get install ssh`
* `sudo pacman -S ssh`

or somehow else.
___

### How to connect

Before we start, the table with credential information of our servers is presented below:

| **Name** | **Address** | **Port** | **Comment** |
|:--------:|:-----------:|:--------:|:-----------:|
| **Main** | `194.58.119.25` | `22`     |             |

|Note: We have to use only a login and password that were provided by the administrator of ILab. If you haven't got it, let us now by [this e-mail address](mailto:pavel.kryukov@phystech.edu).|
|:---------------------------------------------------------:|

|Note: This instruction was made assuming that you are connecting from the MIPT local network. If you are connecting from other network and have some problems, please, let us know by [this e-mail address](mailto:pavel.kryukov@phystech.edu).|
|:--------------------------------------------:|

<a href='Hidden comment: 
More information about our servers and network resources you find in this [http://wiki.ilab.mipt.ru/index.php/Сервера_лаборатории ILab Wiki page].
'></a>

#### PuTTY (GUI) Settings

  1. Open PuTTY
  1. Type the server address and the port in the _Session_ window.
  1. Select _SSH_ radiobutton
  1. Name your session (e.g. `MIPT-MIPS`)
  1. Press _Save_ button.
  1. Next time you're not required to fill all these setting, just double click on your session name.
  1. Press 'Open' button, enter you login and password.

![PuTTY connection settings](https://github.com/MIPT-ILab/ca-lectures/blob/master/pictures/putty_connection_settings.png)

#### PuTTY (CUI) Setting

Typing command
```bash
putty -P <port> <login>@<address>
putty -P 22 pupkin@194.58.119.25
```
will give you same result as in previous paragraph.

#### OpenSSH Setting

Just type `ssh -p <port> <login>@<address>`. For example, `ssh -p 22 pupkin@194.58.119.25`, then type your password and you're free to work.

---

### Copying files

To copy file, you need to use console tools. OpenSSH provides command 'scp', and PuTTY provides you 'pscp'. Syntax of them is common, so below we will use only 'scp'.

|Note: SCP command can be executed only on your local machine, e.g. from cmd or Powershell on Windows and from terminal on Linux|
|:-----------------------------------------------:|

#### Copy file from your machine to server

```bash
scp -P <port> <localpath> <login>@<address>:<remotepath>
```

Example:
```bash
scp -P 8022 my.new.file pupkin@machine.example.com:~/uarchsim
```

|Note: `scp` uses `-P` (capital) flag instead of `-p`|
|:------------------------------------------------:|

#### Copy file from server to your machine

```bash
scp -P <port> <login>@<address>:<remotepath> <localpath>
```

Example:
```bash
scp -P 8022 pupkin@machine.example.com:~/simulator/new.log .
```

|Hint: `scp` syntax is similar to syntax of common `cp` command, `cp <from> <to>`|
|:------------------------------------------------------------------------------:|