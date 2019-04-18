## Perquisites

```
# install homebrew
/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"

# install plugins
brew install jq
brew install fswatch
```
## Run

```
# pull latest kubenv repo, create temp env, deploy branch to env
kubenv pull
kubenv create mkadiri.aws1-test
kubenv deploy-app mkadiri.aws1-test quidco-web-app master

# display services
kubenv status mkadiri.aws1-test

# update all images
kubenv update

# grab container name and assign it to env var
MKADIRI_MASTER_CONTAINER=$(kubenv pods mkadiri.aws1-test | grep web-app | awk '{print $1}')

# update kubenv
kubenv pull
bash ~/Git/kubenv/install.sh remote-only

```