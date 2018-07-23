This page is intended as a reference for maintainers

## Maintaining Branches Across ROS Distros
Current Mainline branch: `indigo-devel`
1) Pull requests should always target the Mainline branch, unless the change is distribution specific.
2) Immediately after a pull request is merged, cherry pick the resulting commit along with its hash into each other ros-distro branch

## Releasing Via Bloom


