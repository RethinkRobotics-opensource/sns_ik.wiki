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

## Running SNS Docker container locally
```
$ cd ~/ros_ws/src/sns_ik
$ git checkout melodic-devel
$ docker run --name=sns-ik-melodic -it -v `pwd`:/root/ws_sns_ik/src/sns_ik rethinkroboticsopensource/sns-ik:melodic-ci-shadow-fixed /bin/bash
```

with the options meaning

`--name=sns-ik-melodic` is naming your current instance

`-it` will give you an interactive session

```-v `pwd`:/root/ws_sns_ik/src/sns_ik``` will bind your current sns_ik git checkout directory into the container

`rethinkroboticsopensource/sns-ik:melodic-ci-shadow-fixed` is the docker hub melodic image for sns-ik shadow fixed

`/bin/bash` pops you into a bash shell when you enter the container



