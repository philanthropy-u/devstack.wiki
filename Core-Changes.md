# Welcome to the devstack wiki!

## Following are the core files that are changed.
### Repo.sh
1. Add repositories to get code for only those services that are required in our project. [line no: 44-48]

```
repos_philu=(
    "https://github.com/philanthropy-u/edx-platform.git"
    "https://github.com/philanthropy-u/philu-edx-theme.git"
    "https://github.com/philanthropy-u/nodebb-theme-philu-community.git"
)
```

2. Add a wrapper function that will call “_clone” internal function with the “repos_philu” we created. [line no: 131-134]

```
clone_philu ()
{
    _clone "${repos_philu[@]}"
}
```


3. Add a case to handle our command which will be added later in this document. From this we will call our wrapper function which we created above.  [line no: 177-178]

```
elif [ "$1" == "clone_philu" ]; then
    Clone_philu
```
