The central repository is a normal `lit serve` process running on a server.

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

To push to this, log in as the lit user and push the tags to upstream.

```sh
ssh lit@luvit.io
git push --tags
```

Currently only @creationix has access and lit user's private key is linked to the @creationix account on github and is protected by a password.