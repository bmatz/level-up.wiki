* Add `C:\projects\shellextension` to user PATH variable
* Add Startup Commands for cmd to `C:\Cmder\config\user-profile.cmd`

### Startup Commands Script
```
call C:\projects\shellextension\alias.cmd
c:
cd \projects
```

### Available aliases

git
===

- `gst` = git status
- `gcl` = git clone git@github.com:$*.git
- `gcb` = git checkout -b $*
- `gcm` = git checkout master
- `gco` = git checkout $*
- `gd` = git diff $*
- `gaa` = git add --all
- `ga` = git add $*
- `gb` = git branch
- `gbl` = git blame $*
- `gl` = git pull
- `gcmsg` = git commit -m $*
- `gm` = git merge $*
- `gmom` = git merge master
- `gsta` = git stash
- `gstp` = git stash pop
- `glg` = git log --stat --color
- `glgp` = git log --stat --color -p
- `gls` = git log --oneline --all --graph --decorate  $*
- `gao` = git remote add origin $*
- `ggp` = gitpush
- `gca` = gitcommitall $*
- `gap` = gitaddallcommitpush $*
- `gruo` = git remote get-url origin

Various
===

- `v` = vim $*
- `e` = exit
- `dc` = docker-compose $*

Hyper-V on/off
===

- `hvon` = bcdedit /set hypervisorlaunchtype auto
- `hvoff` = bcdedit /set hypervisorlaunchtype off

gource
===

- `vgit` = gource --seconds-per-day 0.3 --auto-skip-seconds 1 --logo c:\projects\assets\logo128.png --user-image-dir c:\projects\assets --hide filenames --title $*
- `vgit` - slow=gource --seconds-per-day 0.1 --auto-skip-seconds 1 --logo c:\projects\assets\logo128.png --user-image-dir c:\projects\assets --hide filenames --title $*
- `vgitvhd` = gource -1920x1080 -o out.ppm -r 30 --seconds-per-day 0.1 --auto-skip-seconds 1 --logo c:\projects\assets\logo128.png --user-image-dir c:\projects\assets --hide filenames --title $*
- `vgitv` = gource -1280x720 -o out.ppm -r 30 --seconds-per-day 0.1 --auto-skip-seconds 1 --logo c:\projects\assets\logo128.png --user-image-dir c:\projects\assets --hide filenames --title $*
- `vgitrenderx264` = ffmpeg -y -r 30 -f image2pipe -vcodec ppm -i out.ppm -vcodec libx264 -preset ultrafast -pix_fmt yuv420p -crf 1 -threads 0 -bf 0 out.mp4
- `vgitrenderwebm` = ffmpeg -y -r 30 -f image2pipe -vcodec ppm -i out.ppm -vcodec libvpx -b 10000K out.webm

