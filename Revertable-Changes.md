# Revertable Changes

**/repo.sh (20-24)**

Revert these lines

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