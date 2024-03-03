# The Lab
## Import local repo into docker01
First, we need to install git on docker01. Fortunately for us, git was already installed. from our `/home/(username)` directory, run `git clone https://github.com/(your git user)/(your git repo)`. In our case, this is `git clone https://github.com/Timothy-Champlain/SYS265-01`. We will need to input the username and password. If the password fails to go in (it probably will lol), you will need to create a new key in github to get in. Remember to write it down somewhere, you're going to be using this a lot (pain). Next, we need to create a directory structure within the local repository. Create the docker01 folder, and put some files in there and push them up with: `git add .` `git commit -m "commit message here"` `git push`. Every time you run git push, you will need to input your user and the key I mentioned previously. 

Next, we will make a readme file. Run `echo "docker01 configuration" >> README.md` while in the docker01 folder and then push it up to github. Remember, any files deleted locally can be recalled by running git checkout. Run `rm README.md` to remove the readme file, then `git checkout .`. This will bring back the deleted file. 
## Install git on windows
On the management box, go to [this download link](git-scm.com/download/win) and download the 64-bit git for windows, installing using the defaults. Start git bash (look it up in the search window), and then run git clone like with docker. On the bright side, you can log in with your normal password here. In your main repo directory, make a new directory called mgmt01. We will now make a readme file which tells contains the hostname. We can achieve this with `echo $HOSTNAME >> README.md`. Run `cat README.md` to make sure it worked, and push it up. Now, the docker local repo is out of sync with windows. We can fix this by going into docker and running git pull. 
## Git on web01
Like before, we will need to install git. Just follow [these](https://www.digitalocean.com/community/tutorials/how-to-install-git-on-centos-7) instructions. We must clone the repository, same as before. Next run `mkdir -p linux/{public-keys,centos7}`. In the linux folder, run `sudo vi centos7/secure-ssh.sh`. You will add the following lines:
`#secure-ssh.sh`
`#author (username)`
`#creates a new ssh user using the $l parameter`
`#adds a public key from the local repo or curled from the remote repo`
`#removes roots ability to ssh in`
`echo "ALL YOUR CODE GOES HERE"`

We will be coming back to this file later, but for now push up to github. Now, while in ./linux/public-keys, run `ssh-keygen -t rsa -C "sys265"`. Press enter three times, then run `cp ~/.ssh/id_RSA.pub .`. Add commit and push. Now, in docker, sync your repo again. We will edit the sh script from earlier, replacing `echo "ALL YOUR CODE GOES HERE"` with the following (because of the weird way I did things, I moved the file into the main repo, so the code is written with that in mind):

`sudo useradd -m -d /home/sys256 -s /bin/bash sys265`
`sudo mkdir /home/sys265/.ssh`
`sudo cp linux/public-keys/id_rsa.pub /home/sys265/.ssh/authorized_keys`
`sudo chmod 700 /home/sys265/.ssh`
`sudo chmod 600 /home/sys265/.ssh/authorized_keys`
`sudo chown -R sys265:sys265 /home/sys265/.ssh`

This should create a new user sys265 on your docker01 box that should be able to log in without a password from web01. 