# Developing with Feature-Branches, multiple remotes

## Using Git Bash on a Windows computer

### Create SSH-Keys for Authentication

SSH keys are asymmetric cryptographic key pairs used to authenticate users or servers via SSH without transmitting passwords over the network. Each pair consists of a private key, which remains on the client device, and a public key, which is added to the server's `authorized_keys` file for the respective user account.  \
When establishing a connection, the server uses a challenge-response procedure to verify that the client possesses the private key associated with the authorized public key; the private key is never transmitted during this process.  \
*Ed25519* algorithm should be used for GitHub Authentication  \
*RSA-4096* algorithm can be used as 'fallback' for 'all' systems

* check for already existing SSH-Keys
* `$ls ~/.ssh`

  If no ssh-key pairs available:  \
  `$ssh-keygen -t ed25519 -C "bernd.furnier@fu-net.de"`  \
  `Generating public/private ed25519 key pair.`  \
  `Enter file in which to save the key (...): C:/Users/bernd/.ssh/github-key`  \
  `Enter passphrase for ... (empty for no passphrase):`

### Configuring .bashrc for starting ssh-agent

add in `~/.bashrc`:

```bash
# Start the SSH agent once and reuse it
SSH_ENV="$HOME/.ssh/agent-environment"

start_agent() {
    ssh-agent -s > "$SSH_ENV"
    chmod 600 "$SSH_ENV"
    . "$SSH_ENV" >/dev/null
}

if [ -f "$SSH_ENV" ]; then
    . "$SSH_ENV" >/dev/null

    if ! kill -0 "$SSH_AGENT_PID" 2>/dev/null; then
        start_agent
    fi
else
    start_agent
fi
```

excute after closing `bashrc`:

```bash
$source ~/.bashrc
```

## Setup GIT project on local computer

1. Create project folder, e.g. `git-mult-repos`

2. Switch to this project folder

   - `$ git init`
   - `$ git status` shows `...git-mult-repos (master)`
   - Create on branch <span style="color:blue">master</span> the files
     - `README.md`
     - `LICENSE.md`
  
3. Files `README.md` und `LICENSE.md` in lokalem GIT-repository speichern

   - `$ git status`
   - `On branch master`
   - `No commits yet`

    ```text
    Untracked files
      (use "git add <file>..." to include in what will be committed)
        LICENSE.md
        README.md
    ```

    `nothing added to commit but untracked files present (use "git add" to track)`

   - `$ git add .`

    ```text
      $ git commit -m "init with README.md LICENSE.md"
      [master (root-commit) 57759ac] init with README.md LICENSE.md
      2 files changed, 80 insertions(+)
      create mode 100644 LICENSE.md
      create mode 100644 README.md
    ```

4. Addendum Create Feature-Branch `work`

   - `$ git checkout -b work`
   - Create file `workflow.md`
   - Write steps of workflow in file `workflow`

5. Save changes in fie `workflow.md' in local GIT repository

   - `$ git status`
   - `On branch work`
   - `Changes not staged for commit:`
     - `(use "git add <file>..." to update what will be committed)`
     - `(use "git restore <file>..." to discard changes in working directory)`
       - `modified:   workflow.md`
   - `$ git add .`
   - `$ git status`
   - `On branch work`
   - `Changes to be committed:`
     - `(use "git restore --staged <file>..." to unstage)`
       - `modified:   workflow.md`
   - `git status`
   - `On branch work`
   - `nothing to commit, working tree clean`
6. Add remote repository 1: gitrpi, the in house GIT server on Rasperry PI
  
7. Add remote repository 2: GitHub, for publishing projects

   - Add remote GitHub SSH URL of project
     - Go to your repository on GitHub via *github.com*
     - Click on **Code** button and copy the SSH URL:
     - `git@github.com:BeFuCo/git-mult-repos.git`
     - Add remote 2 upstream:
     - `git remote add upstream git@github.com:BeFuCo/git-mult-repos.git`
   - List all remotes:
     - `git remote -v`
     - `origin  ssh://beka@gitrpi:/mnt/usbdrv/git-mult-repos.git (fetch)`
     - `origin  ssh://beka@gitrpi:/mnt/usbdrv/git-mult-repos.git (push)`
     - `upstream        git@github.com:BeFuCo/git-mult-repos.git (fetch)`
     - `upstream        git@github.com:BeFuCo/git-mult-repos.git (push)`
   - Configure primary remote
     - Though you can add multiple remotes, usually, each branch of your project can be configured to track a single remote branch. You can setup a branch to track a remote branch as follows:
       - Change local branch - e.g. branch master - :
       - `git checkout master`
       - Configure local branch to track a remote branch.
         - The name of the reomote branch is usually the same as your local branch
       - `git branch -u origin/master`
         - In this case: primary remote branch master on *gitrpi* is local branch master

8. Update `master` branch with changes in file `workflow`
from Feature-Branch `work`

   - Ensure that no changes have been made to files in the master branch
   - `$ git checkout master`
   - `$ git --ff-only` <-- Only fast-forward-merge allowed. This means that if there are local changes, the merge will be aborted
