# Update BaseX on server

Steps needed to update the BaseX XML database on our server.

1. wget from BaseX, e. g. `wget http://files.basex.org/releases/9.0.2/BaseX902.zip`
2. unzip -d (e. g. `unzip -d bx9 BaseX902.zip`)
3. stop the server
3. move old basex to basexold
4. move new basex to basex
5. cp -R (or rsync) from old to new directories: data, repo, webapp (esp. static, restxq, and *.xq)
