### Introduction

[GIT](https://git-scm.com/) is a popular [Version Control System](https://en.wikipedia.org/wiki/Version_control_system). VCS is useful tool for teamwork: a lot of people can work in one project without disturbance of each other.
___
### How it works

There is a special storage called **"repository"**. It contains all enumerated versions (revisions) of projects, from first one to the latest. Allowed users can download (**"clone"**) this repository to their local machine — this operation is called **"cloning"**. Since cloned repository is equal to original one, user may do any operations (including modification, adding new files, etc) locally. Once user decides that his changes should be used by other team members, he performs commit. Commit is uploading of changes in the user's working copy to the repository. Every committed changes are received a unique revision number (SHA-1). To download these changes other users should update their working copies using the `git pull` command.

The full description of GIT capabilities could be seen in [official documentation](https://git-scm.com/book/en/v2)
___
### How to install GIT

_source: <https://git-scm.com/book/en/v2/Getting-Started-Installing-Git>_

#### ![](http://mlug.linux.by/wp-content/plugins/wp-useragent/img/16/os/linux.png) Installing on Linux
If you want to install Git on Linux via a binary installer, you can generally do so through the basic package-management tool that comes with your distribution. If you’re on Fedora for example, you can use yum:  
`$ sudo yum install git`

If you’re on a Debian-based distribution like Ubuntu, try apt-get:  
`$ sudo apt-get install git`

For more options, there are instructions for installing on several different Unix flavors on the Git website, at <http://git-scm.com/download/linux>.

_**Note**: Our project uses GitHub for code hosting. To work with it Linux users might be required to generate SSH keys. Follow [this](https://help.github.com/articles/generating-ssh-keys/#platform-all) procedure if you face any troubles with cloning project repository at first time_

#### ![](http://res1.windows.microsoft.com/resbox/en/6.3/main/aa922834-ed43-40f1-8830-d5507badb56c_39.jpg) Installing on Windows

There are also a few ways to install Git on Windows. The most official build is available for download on the Git website: <http://git-scm.com/download/win>. Note that this is a project called **Git for Windows**, which is separate from Git itself; for more information on it, go to <https://git-for-windows.github.io/>.

Another easy way to get Git installed is by installing **GitHub for Windows**: <http://windows.github.com>. The installer includes a command line version of Git as well as the GUI. It also works well with Powershell, and sets up solid credential caching and sane CRLF settings. **This option is preferable for project members**.
___
#### Getting started with GitHub

___
#### GIT basic operations

##### Cloning - `git clone`

Documentation - <http://git-scm.com/docs/git-clone>

###### Linux / Git Shell

Cloning is operation of copying a repository on local drive  
`git clone <repository-url> [<local-folder>]`

For example, to clone our project repository to your harddrive type in command line:  
`git clone git@github.com:MIPT-ILab/mipt-mips-2015.git my_ilab_project`  
and you will get the latest version of the repository (called _HEAD_) in _my_ilab_project_ folder. This will be a **full copy** of repository, hosted on GitHub

###### GitHub web interface

Cloning on GitHub called **Fork**. To fork our project go to <https://github.com/MIPT-ILab/mipt-mips-2015>, press _Fork_ button (upper right corner). Then go to _Settings_ and in _Repository name_ box rename project like _mipt-mips-2015-name-surname_ (e.g. _mipt-mips-2015-igor-smirnov_). Thats it, you've just cloned project repo!