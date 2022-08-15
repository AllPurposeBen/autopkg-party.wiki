## Choose and base configure a host
* Doesn’t need to be a particularly powerful machine, this workflow is network heavy but relatively light computationally.
* Must have sufficient space to sync the munki repo from S3, plus maybe 50%. 
* Disable system sleep as this host must stay online.
* It’s advisable to also disable the screen saver as it can be resource intensive. Screen sleep is a better option.
* Configure any remote management services you plan to use, like SSH or ARD, if not already configured.
* Lastly, set any other “look&feel” type settings you want to or any apps you find helpful, like alternate browsers and a text editor.

## Install homebrew
* You’ll be prompted for a password and to agree early in the process. This also downloads and installs Xcode CLI tools.
  * `/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"`

## Install munki tools
* Download the current pkg from[here](https://github.com/munki/munki/releases/latest) and install. 
* You may need to right click -> open to get Installer.app to run since munki is unsigned currently.

## Install Autopkg
* Download the current pkg from [here](https://github.com/autopkg/autopkg/releases/latest) and install.
* You may need to right click -> open to get Installer.app to run since munki is unsigned currently.
* Optional: Install MunkiAdmin current release from [here](https://github.com/hjuutilainen/munkiadmin/releases).

## Optional: Setup AWS CLI tools
* If you plan to sync your munki repo up/down from this host, you'll need the aws cli tools.
  * `brew install awscli`
* Configure you AWS account credentials with `aws configure`.

## Clone this repo
* Optional: If you want to keep your autopkg overrides and config for this tool in version control, create/clone a repo for that as well.
* Go ahead and `cd` into the repo as all further references will assume your current working director is the repo root.

## Configure global variables file
* Duplicate the file `global_vars-dist.txt` in this repo and rename it `global_vars.txt`. 
  * It must stay in this repo and is gitignored.
* Edit `global_vars.txt`, filling in variables relevant to your host:
```
S3_REPO_URL='' # URL for the munki repo S3 bucket, used by s3_sync.sh
MUNKI_REPO_PATH='' # Local munki repo path, used for pretty much all tools
AP_OVERRRIDE_PATH='' # Path to where you want to keep your overrides
AP_REPO_LIST_PATH='' # Path to where you keep your txt list of repos to clone
AP_RECIPE_LIST_PATH='' # Path to where you keep your txt list of recipes to run
SLACK_WEBHOOK_URL='' # Slackbot webhook URL, don't include "https://"
SYNC_MUNKI_DOWN_COMMAND='' # Full command, with arguments, to accomplish an sync of the munki repo down from cloud
SYNC_MUNKI_UP_COMMAND='' # Full command, with arguments, to accomplish an sync of the munki repo up from cloud
LOG_FILES_TO_KEEP='14' # Number of log files to keep before auto pruning
```

## Test your setup
* If you sync your munki via S3 or another method (maybe SFTP), test the sync with:
  * `./scripts/autopkg_party.sh --manual-sync-down`
* Try a single recipe run:
  * `./scripts/autopkg_party.sh --recipe <some override you've made>`
* If that's successful, try a full run:
  * `./scripts/autopkg_party.sh --all`

## Set a run schedule
* Copy the provided launch agent plist:
```
mkdir -p ~/Library/LaunchAgents
cp ./scripts/local.autopkg-party.daily.plist ~/Library/LaunchAgents/
```
* Edit that plist on line 9 to reference the correct path to `autopkg_party.sh` for your setup.
  * This plist also defaults to running once a day, at 9AM. You can change this trigger as you wish.
* Load the launch agent
  * `launchctl load -w ~/Library/LaunchAgents/local.autopkg-party.daily.plist`

