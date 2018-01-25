# Tip and tricks to use eXist-DB in production

## Sharing a private git hub repository

1. the application code depot you deploy next to the oppidum depot is private
2. you are working with several developers with different private depot login (eg. on github or bitbucket)

Consequently it may happen that you cannot execute `git pull`. This is the case if the depot has been cloned by your fellow developer or if s/he did the last release !

In that situation edit `.git/config` configuration in the depot home folder before you run a git command. You must replace the user name encoded in the _url_ property in the _[remote "origin"]_ section of the file. For instance in the next example replace _myusername_ with your bitbucket acount name (same is true with an https url). This is safe and will not compromise your depot :

```
$more .git/config 
[core]
        repositoryformatversion = 0
        filemode = true
        bare = false
        logallrefupdates = true
        ignorecase = true
        precomposeunicode = true
[remote "origin"]
        url = ssh://git@bitbucket.org/myusername/super-application.git
        fetch = +refs/heads/*:refs/remotes/origin/*
[branch "master"]
        remote = origin
        merge = refs/heads/master
```



