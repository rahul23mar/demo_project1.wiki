
RR045760@W1651641 MINGW64 ~
$ git config
usage: git config [<options>]

Config file location
    --global              use global config file
    --system              use system config file
    --local               use repository config file
    -f, --file <file>     use given config file
    --blob <blob-id>      read config from given blob object

Action
    --get                 get value: name [value-regex]
    --get-all             get all values: key [value-regex]
    --get-regexp          get values for regexp: name-regex [value-regex]
    --get-urlmatch        get value specific for the URL: section[.var] URL
    --replace-all         replace all matching variables: name value [value_regex]
    --add                 add a new variable: name value
    --unset               remove a variable: name [value-regex]
    --unset-all           remove all matches: name [value-regex]
    --rename-section      rename section: old-name new-name
    --remove-section      remove a section: name
    -l, --list            list all
    -e, --edit            open an editor
    --get-color           find the color configured: slot [default]
    --get-colorbool       find the color setting: slot [stdout-is-tty]

Type
    --bool                value is "true" or "false"
    --int                 value is decimal number
    --bool-or-int         value is --bool or --int
    --path                value is a path (file or directory name)

Other
    -z, --null            terminate values with NUL byte
    --name-only           show variable names only
    --includes            respect include directives on lookup
    --show-origin         show origin of config (file, standard input, blob, command line)


RR045760@W1651641 MINGW64 ~
$ git config -list -show -origin
error: did you mean `--list` (with two dashes ?)

RR045760@W1651641 MINGW64 ~
$ git config --list -show -origin
error: did you mean `--show` (with two dashes ?)

RR045760@W1651641 MINGW64 ~
$ git config --global user.name "rahul23mar"

RR045760@W1651641 MINGW64 ~
$ git config --global user.email aaryan.rahul@gmail.com

RR045760@W1651641 MINGW64 ~
$ git config --global core.editor emacs

RR045760@W1651641 MINGW64 ~
$ git config --list
core.symlinks=false
core.autocrlf=true
core.fscache=true
color.diff=auto
color.status=auto
color.branch=auto
color.interactive=true
help.format=html
rebase.autosquash=true
http.sslcainfo=C:/Program Files/Git/mingw64/ssl/certs/ca-bundle.crt
diff.astextplain.textconv=astextplain
filter.lfs.clean=git-lfs clean -- %f
filter.lfs.smudge=git-lfs smudge -- %f
filter.lfs.required=true
filter.lfs.process=git-lfs filter-process
credential.helper=manager
difftool.sourcetree.cmd='' "$LOCAL" "$REMOTE"
mergetool.sourcetree.cmd=''
mergetool.sourcetree.trustexitcode=true
user.name=rahul23mar
user.email=aaryan.rahul@gmail.com
core.editor=emacs

RR045760@W1651641 MINGW64 ~
$ git config --global core.editor "c:/program files/notepad++/notepad++.exe -multiinst -nosession"

RR045760@W1651641 MINGW64 ~
$ git config --list
core.symlinks=false
core.autocrlf=true
core.fscache=true
color.diff=auto
color.status=auto
color.branch=auto
color.interactive=true
help.format=html
rebase.autosquash=true
http.sslcainfo=C:/Program Files/Git/mingw64/ssl/certs/ca-bundle.crt
diff.astextplain.textconv=astextplain
filter.lfs.clean=git-lfs clean -- %f
filter.lfs.smudge=git-lfs smudge -- %f
filter.lfs.required=true
filter.lfs.process=git-lfs filter-process
credential.helper=manager
difftool.sourcetree.cmd='' "$LOCAL" "$REMOTE"
mergetool.sourcetree.cmd=''
mergetool.sourcetree.trustexitcode=true
user.name=rahul23mar
user.email=aaryan.rahul@gmail.com
core.editor=c:/program files/notepad++/notepad++.exe -multiinst -nosession

RR045760@W1651641 MINGW64 ~
$ git clone https://github.com/rahul23mar/demo_project1.git
Cloning into 'demo_project1'...
remote: Enumerating objects: 9, done.
remote: Counting objects: 100% (9/9), done.
remote: Compressing objects: 100% (6/6), done.
remote: Total 9 (delta 0), reused 3 (delta 0), pack-reused 0
Unpacking objects: 100% (9/9), done.

RR045760@W1651641 MINGW64 ~
$ cd demo_project1

RR045760@W1651641 MINGW64 ~/demo_project1 (master)
$ vi rahul.txt

RR045760@W1651641 MINGW64 ~/demo_project1 (master)
$ ll
total 3
-rw-r--r-- 1 RR045760 1049089   0 Jun 27 15:11 a.txt
-rw-r--r-- 1 RR045760 1049089 156 Jun 27 15:11 index.html
-rw-r--r-- 1 RR045760 1049089  13 Jun 27 15:12 rahul.txt
-rw-r--r-- 1 RR045760 1049089  32 Jun 27 15:11 README.md

RR045760@W1651641 MINGW64 ~/demo_project1 (master)
$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
Untracked files:
  (use "git add <file>..." to include in what will be committed)

        rahul.txt

nothing added to commit but untracked files present (use "git add" to track)

RR045760@W1651641 MINGW64 ~/demo_project1 (master)
$ git add rahul.txt
warning: LF will be replaced by CRLF in rahul.txt.
The file will have its original line endings in your working directory.

RR045760@W1651641 MINGW64 ~/demo_project1 (master)
$ git status
On branch master
Your branch is up-to-date with 'origin/master'.
Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

        new file:   rahul.txt


RR045760@W1651641 MINGW64 ~/demo_project1 (master)
$ git commit -m "commit this file"
[master 98aedbc] commit this file
 1 file changed, 1 insertion(+)
 create mode 100644 rahul.txt

RR045760@W1651641 MINGW64 ~/demo_project1 (master)
$ git status
On branch master
Your branch is ahead of 'origin/master' by 1 commit.
  (use "git push" to publish your local commits)
nothing to commit, working tree clean

RR045760@W1651641 MINGW64 ~/demo_project1 (master)
$ ll
total 3
-rw-r--r-- 1 RR045760 1049089   0 Jun 27 15:11 a.txt
-rw-r--r-- 1 RR045760 1049089 156 Jun 27 15:11 index.html
-rw-r--r-- 1 RR045760 1049089  13 Jun 27 15:12 rahul.txt
-rw-r--r-- 1 RR045760 1049089  32 Jun 27 15:11 README.md

RR045760@W1651641 MINGW64 ~/demo_project1 (master)
$ git push origin master
fatal: HttpRequestException encountered.
   An error occurred while sending the request.
Username for 'https://github.com': rahul23mar
Counting objects: 3, done.
Delta compression using up to 4 threads.
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 281 bytes | 0 bytes/s, done.
Total 3 (delta 1), reused 0 (delta 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To https://github.com/rahul23mar/demo_project1.git
   a56b475..98aedbc  master -> master

RR045760@W1651641 MINGW64 ~/demo_project1 (master)
$
