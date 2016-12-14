## Given read and write access at the catalog level 
The how-to documented here: https://github.com/informatics-isi-edu/ermrest/blob/master/api-doc/rest-catalog.md

we need to know what is the URI for the isrd-testers group.

A script like this will do it locally:

```
#!/bin/sh
# 1 - database
# 2 - acl
# 3 - rolename (like a globus uri)
psql -c "insert into _ermrest.meta (key, value) values ('${2}', '${3}');" ${1}
```

It can be run like:

```
isrd-dev::ermrestddl[~] ./update_acl.sh facebase-legacy "content_write_user" "https://auth.globus.org/9d596ac6-22b9-11e6-b519-22000aef184d"
```

If the acl already exists, it will fail like this:

```
ERROR:  duplicate key value violates unique constraint "meta_key_value_key"
DETAIL:  Key (key, value)=(content_write_user, https://auth.globus.org/9d596ac6-22b9-11e6-b519-22000aef184d) already exists.
```

I put that script under the `ermrestddl` user on 'dev.isrd.isi.edu'.

I ran the test on all the original catalogs like `facebase-legacy`, `facebase-isa`, `rbk`, `gpcr` and they already had those permissions set. I ran on one of the newer `_ermrest...` catalogs and the first one did not have the perms -- does now.

Anyone can do this for any catalog they create.