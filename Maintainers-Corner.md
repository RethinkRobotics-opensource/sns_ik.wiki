This page is intended as a reference for maintainers

## Maintaining Branches Across ROS Distros
Current Mainline branch: `indigo-devel`
1) Pull requests should always target the Mainline branch, unless the change is distribution specific.
2) Immediately after a pull request is merged, git pull the resulting commit down locally into the current mainline branch

```$ git pull origin indigo-devel```

3) cherry pick the resulting commit along with its hash into each other ros-distro branch
```
$ git checkout kinetic-devel 
$ git cherry-pick -x abcdef
$ git checkout melodic-devel
$ git cherry-pick -x abcdef
```
where commit hash of the merged pull request is `abcdef`

## Releasing Via Bloom


