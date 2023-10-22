> [Wiki](https://github.com/rucool/glideradm/wiki) ▸ **glideradm user account**

Documentation on configuring and using github for repo contributions.

# Contents
- [SSH tricks](ssh-tricks)
    - [Passwordless authentication](#passwordless-authentication)
    - [Proxy Jumps](#proxy-jumping)
- [User glideradm](#user-glideradm)
- [git Personal Access Token Configuration](#github-personal-access-token-configuration)

## SSH Tricks

The [secure shell protocol (ssh)](https://www.ssh.com/academy/ssh/protocol) provides a number of conveniences for logging into and jumping between DMCS and external servers.

### Passwordless Authentication

1. Create a authentication key using ssh-keygen
2. Copy the created public key to the remote server using ssh-copyid
3. If not already present, create $HOME/.ssh/config
4. Open $HOME/.ssh/config and add the following:

        host imcs
        Hostname boardwalk.marine.rutgers.edu
        IdentityFile ~/.ssh/KEY
        IdentitiesOnly yes

where __KEY__ is the name of the key you created in #1.

### Proxy Jumping
SSH provides proxy jumping as a means of quickly and securely jumping between servers.  Proxy jumps are defined in the user's __$HOME/.ssh/config__ file. Once you've set up [passwordless authentication](#passwordless-authentication), you define a proxy jump that allows you to quickly log in to another server inside the DMCS DMZ.

1. To ssh into arctic-new.marine.rutgers.edu without logging into boardwalk.marine.rutgers.edu first, open $HOME/.ssh/config and add the following to your $HOME/.ssh/config file:

        host arctic-new
        Hostname arctic-new.marine.rutgers.edu
        IdentityFile ~/.ssh/KEY
        IdentitiesOnly yes
        Port 22
        ProxyJump imcs

where __KEY__ is the name of the key you created in [passwordless authentication](#passwordless-authentication). The __ProxyJump__ directive tells ssh to authenticate through the imcs ssh shortcut you created in [passwordless authentication](#passwordless-authentication) and then log into arctic-marine.rutgers.edu.  Now, instead of doing:

    > ssh kerfoot@boardwalk.marine.rutgers.edu

and entering your password, then:

    > ssh kerfoot@arctic-new.marine.rutgers.edu

and entering your password, you can just do the following:

    > ssh arctic-new

and you will be automatically logged into arctic-new.marine.rutgers.edu


## User glideradm

The ability to become user glideradm is controlled by DMCS IT. Existing DMCS users must request to be added to the list of approved users. Once you have logged into a DMCS server, you can become user glideradm using:

    > sudo su - glideradm

## github Personal Access Token Configuration
github now [requires the use of Personal Access Tokens](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token) to push commits. Personal access tokens (PAT) are created by each contributor and used to authenticate (in the place of passwords) when committing to the repository. Here are the steps for storing a PAT after you create it:

- Copy the PAT immediately (you won't be able to see it again after you leave the page).
- Use the following to register the PAT for this repo, i.e.:

        git remote set-url origin https://<PAT>@github.com/<USERNAME>/<REPOSITORY>.git

where PAT is the personal access token. For this repository, the command is:

        git remote set-url origin https://<PAT>@github.com/rucool/glideradm.git

You should now be able to push commits to the repo by staging a commit and then pushing it:

    > git commit -m 'my message' FILE
    > git push

