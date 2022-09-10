**问题描述：**
$  git push -u origin master
Logon failed, use ctrl+c to cancel basic credential prompt.
remote: Permission to Saussurea227/AI_learning.git denied to Saussurea227.
fatal: unable to access 'https://github.com/Saussurea227/AI_learning.git/': The requested URL returned error: 403

**解决**：
将.git下的config文件改为如下
`[core]
repositoryformatversion = 0
filemode = false
bare = false
logallrefupdates = truesymlinks = false
ignorecase = true
[ remote "origin"]
url = git@github.com:github的名字/库的名字.gitfetch = +refs/heads /* :refs /remotes/origin/*[ branch "master"]
remote = origin
merge = refs/heads/master
`
转自：https://blog.csdn.net/qq_41485414/article/details/80817709