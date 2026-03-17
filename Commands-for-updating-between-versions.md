Branch rename:

```
git branch -m master main
git fetch origin
git branch -u origin/main main
git remote set-head origin -a
```

OMT removal:

```
rm ~/.tmux.conf* ; ln -s ~/.jldcfg/tmux.cfg ~/.tmux.conf
```