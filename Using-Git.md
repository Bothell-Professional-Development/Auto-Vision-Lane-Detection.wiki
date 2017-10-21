A good reference for svn users:
 - https://www.git-tower.com/blog/git-for-subversion-users-cheat-sheet/
 - http://assets.osteele.com/images/2008/git-transport.png

For our project, it starts with downloading **TortoiseGit** per [Project ramp up](Project ramp up)

Then create a ssh key with 'PUTTYgen':

[[images/puttygen-createkey.png]]

After saving, the public key will then be copied into the SSH Keys section of your Gitlab settings (upper right corner).

Then click the copy button on the main project page:

[[images/project-ssh-link.png]]

Clone the project into your desired folder:

[[images/tortoisegit-git-clone.png]]

[[images/tortoisegit-git-clone-with-key.png]]