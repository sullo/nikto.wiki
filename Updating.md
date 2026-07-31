While older versions of Nikto used the `-update` option, as of version 2.1.6 the [git](https://git-scm.com/) tool should be used to update (and install) Nikto. Most operating systems have an installer or package for git, and many programs with UI functionality also exist.

```
git pull
```

Every attempt is made by the maintainers to ensure that the git master branch is stable and working properly at all times. If and when major changes are planned, this work will be performed in a new branch to prevent breaking current users and installations.

**Startup version check**

On startup (unless `-nocheck` is set), Nikto queries `VERSION_API` to see whether a newer release is available. Successful checks are cached for **6 hours** in:

```
EXECDIR/.last_update_check
```

While that cache is fresh, Nikto does not contact the API again. It still may warn that the install is out of date using the cached remote version/epoch.

**Force a fresh check**

Delete the cache file, then run Nikto again:

```
rm EXECDIR/.last_update_check
```

On Windows (from the Nikto program directory):

```
del .last_update_check
```

Failed network/API checks do **not** write the cache, so the next run will retry. Use `-nocheck` to skip the version check entirely.

The local install epoch used for comparison (git checkouts) comes from `EXECDIR/.timestamp`. That file is separate from `.last_update_check` and is not what you delete to force a retry.
