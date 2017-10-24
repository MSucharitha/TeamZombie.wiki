If your repository does not have a .gitignore before the .gitignore was added, please run the following commands in order to commit properly and merge without issues.

```
$ git fetch
$ git rm -r --cached .
$ git add .
$ git commit -m "some message"
$ git pull origin master
```

Then, if necessary, commit again and finally run

```
$ git push origin master
```