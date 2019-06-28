# Revertable Changes

**/repo.sh (20-24)**

We made this change because 
* Our master branch is not up to date with edX ironwood release, We have cloned edX release `ironwood.2` to our branch `philu.ironwood.master`. 
* `OPENEDX_RELEASE` variable is also used to pull docker image e.g `ironwood.master` or `ironwood.2`, But we don't want to change our `OPENEDX_GIT_BRANCH` to `ironwood.master` or `ironwood.2`. 

Once we are done with edX upgrade to ironwood release and have our own docker image, we can revert these changes

```
if [ -n "${OPENEDX_RELEASE}" ]; then
    OPENEDX_GIT_BRANCH=philu.ironwood.master
else
    OPENEDX_GIT_BRANCH=philu.ironwood.master
fi
```

to 

```
if [ -n "${OPENEDX_RELEASE}" ]; then
    OPENEDX_GIT_BRANCH=open-release/${OPENEDX_RELEASE}
else
    OPENEDX_GIT_BRANCH=master
fi
```