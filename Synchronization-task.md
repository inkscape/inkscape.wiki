# How to synchronize launchpad sources to this repository

## Initial setup

(Need to fully document here how to get the first checkout from Launchpad... that's the HARD part)

```bash

cp -r inkscape/ inkscape-bzr-original
cd inkscape-bzr-original/
git checkout --orphan bzr-original
git rm -rf .
vim .gitignore
git add .gitignore 
git commit --date=2000-01-01 --message='Initial commit with .gitignore'
git push
```

## Migrate the first revision

```bash
REVNO=1
bzr revert -r$REVNO
bzr log -r$REV --long > /tmp/bzrimporttmp
COMMITTER=$(cat /tmp/bzrimporttmp | sed -ne 's/^committer: //p')
TIMESTAMP=$(cat /tmp/bzrimporttmp | sed -ne 's/^timestamp: //p')
MESSAGE=$(cat /tmp/bzrimporttmp | sed -ne '/^message:/{s///; :a' -e 'n;p;ba' -e '}')
git add .
git commit --all --author="$COMMITTER" --date="$TIMESTAMP" --message="$REVNO: $MESSAGE"
```

## Periodic updating

```bash
bzr update
git checkout bzr-original
git pull origin bzr-original
REVNO=$(git log -1 --format=%s | sed -ne 's/:.*//p')
LATEST_AVAILABLE=$(bzr version-info | sed -ne 's/^revno: //p')
while [ $REVNO -lt $LATEST_AVAILABLE ]; do
  let REVNO=REVNO+1
  echo "DOING $REVNO"
  bzr revert -r$REVNO
  bzr log -r$REVNO --long > /tmp/bzrimporttmp
  COMMITTER=$(cat /tmp/bzrimporttmp | sed -ne 's/^committer: //p')
  TIMESTAMP=$(cat /tmp/bzrimporttmp | sed -ne 's/^timestamp: //p')
  MESSAGE=$(cat /tmp/bzrimporttmp | sed -ne '/^message:/{s///; :a' -e 'n;p;ba' -e '}')
  git add .
  git commit --all --author="$COMMITTER" --date="$TIMESTAMP" --message="$REVNO: $MESSAGE"
  git push origin bzr-original
done
```