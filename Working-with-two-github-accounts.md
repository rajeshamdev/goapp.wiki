
**1) Generate SSH Keys for Each GitHub Account:**

    ssh-keygen -t rsa -b 4096 -C "email used for github account1" -f ~/.ssh/id_rsa_rajeshamdev
    ssh-keygen -t rsa -b 4096 -C "email used for github account2" -f ~/.ssh/id_rsa_lsraj

Note: When prompted for a passphrase - either leave it empty or set a passphrase for extra security.


**2) Add the SSH Keys to the SSH Agent:** add both keys to the SSH agent. 

    eval "$(ssh-agent -s)"
    ssh-add ~/.ssh/id_rsa_rajeshamdev
    ssh-add ~/.ssh/id_rsa_lsraj
  
**3) Add the SSH Keys to GitHub Accounts:**

For Account 1, copy the SSH key from ~/.ssh/id_rsa_lsraj.pub:

    pbcopy < ~/.ssh/id_rsa_lsraj.pub 

For Account 2, copy the SSH key from ~/.ssh/id_rsa_rajeshamdev.pub:

    pbcopy < ~/.ssh/id_rsa_rajeshamdev.pub 

Go to your GitHub each account's SSH settings [GitHub SSH Keys](https://github.com/settings/keys)
and add the copied SSH key.

**4) Edit ~/.ssh/config as below:**

    # Account 1 (default GitHub account)
    Host github.com-rajeshamdev
      HostName github.com
      User git
      IdentityFile ~/.ssh/id_rsa_rajeshamdev

    # lsraj account (second GitHub account)
    Host github.com-lsraj
      HostName github.com
      User git
      IdentityFile ~/.ssh/id_rsa_lsraj


**5) Clone Repositories Using the Correct Account:** When cloning a repository, use the alias specified in the config file.

For lsraj account :

    git clone git@github.com-lsraj:lsraj/repo.git

For rajeshamdev account :

    git clone git@github.com-rajeshamdev:rajeshamdev/repo.git

**6) Switch Between Accounts:**

After setting up SSH keys and the SSH config file, you can push or pull from different accounts by simply cloning the repository with the appropriate SSH alias. When working with repositories, Git will automatically use the correct SSH key based on the alias used in the remote URL (e.g., github.com-lsraj for Account 1, and github.com-rajeshamdev for Account 2).

**OPTIONAL:**

**7) Update prior git clones after the above config changes:**

If you have prior git pulls before setting up above SSH keys, do the below steps. Check the current remote URL and update the remote URL to use the correct SSH host alias:

    git remote -v
    git remote set-url origin git@github.com-rajeshamdev:rajeshamdev/goapp.git
    git remote -v
    git pull

