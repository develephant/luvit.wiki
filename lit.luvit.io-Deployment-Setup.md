The central repository is a normal `lit serve` process running on a server.

# Deploying a Lit Update

To deploy an lit update, you only need to login to the `lit.luvit.io` machine with any sudo enabled user.  Then update lit and run the deploy target.

```
ssh luvit.io
cd lit
git pull
make deploy
```

This will build a new lit binary, install it to `/usr/local/bin` and restart the `lit` systemd service.

# Lit User

The lit server is being run as the `lit` user.  It has a custom config file at `/home/lit/lit-config` containing just one line:

```
database: /home/lit
```

Thus the home folder of the `lit` user *is* the central database.

To delete a published package, simply remote it's ref.  For example

```
rm refs/tags/creationix/bad-idea/v0.1.2
```

There is a manual backup of the data at https://github.com/luvit/lit-backup/.

If you have deleted tags and wish to delete them from the github backup, run this before pushing new tags:

```sh
git ls-remote | sed -e 's/.*refs\/tags\/\(.*[0-9]\)$/:\1/' | grep -v '{}' | xargs git push origin
```

To push to this, log in as the lit user and push the tags to upstream.

```sh
ssh lit@luvit.io
git push --tags
```

Currently only @creationix has access and lit user's private key is linked to the @creationix account on github and is protected by a password.