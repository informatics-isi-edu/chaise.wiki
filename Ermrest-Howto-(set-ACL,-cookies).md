## Giving read and write access at the catalog level

For background, see the [ERMrest catalog protocol document](https://github.com/informatics-isi-edu/ermrest/blob/master/api-doc/rest-catalog.md).

Generally, we will want to add the `isrd-testers` group to a catalog for interactive testing. The globus ID for this group is `https://auth.globus.org/9d596ac6-22b9-11e6-b519-22000aef184d`.

A script like this will do it locally:

```
#!/bin/sh
# 1 - database
# 2 - acl
# 3 - rolename (like a globus uri)
psql -c "insert into _ermrest.meta (key, value) values ('${2}', '${3}');" ${1}
```

The above script can be found at `dev.isrd.isi.edu:/home/ermrest/update_acl.sh`.

It can be run like:

```
isrd-dev::ermrest[~] ./update_acl.sh facebase-db "content_write_user" "https://auth.globus.org/9d596ac6-22b9-11e6-b519-22000aef184d"
```

If the acl already exists, it will fail like this:

```
ERROR:  duplicate key value violates unique constraint "meta_key_value_key"
DETAIL:  Key (key, value)=(content_write_user, https://auth.globus.org/9d596ac6-22b9-11e6-b519-22000aef184d) already exists.
```

Anyone can do this for any catalog they create.