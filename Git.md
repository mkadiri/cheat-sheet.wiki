```# returns account used to push/pull
git remote -v

# change remote branch
git remote set-url origin [URL]

# switch accounts
git config --global user.name 'mkadiri'
git config --global user.email 'my@email.com'

# delete tags
git push --delete origin v1.11.1 && git tag --delete v1.11.1  

# revert code to a previous commit
git reset --hard head~1

# store credentials
git config credential.helper store
git pull

```