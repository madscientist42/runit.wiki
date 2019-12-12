## Name

runsvchdir - change services directory of runsvdir(8)

## Synopsis

runsvchdir dir

## Description

dir is a services directory for the use with runsvdir(8). If dir does not start with a slash, it is searched in /etc/runit/runsvdir/. dir must not start with a dot.

runsvchdir switches to the directory /etc/runit/runsvdir/, copies current to previous, and replaces current with a symlink pointing to dir.

_**Normally**_ /service is a symlink to current, and runsvdir(8) is running /service/.

## Exit Codes

runsvchdir prints an error message and exits 111 on error. runsvchdir exits 0 on success.

## Files

/etc/runit/runsvdir/previous  
/etc/runit/runsvdir/current  
/etc/runit/runsvdir/current.new  

## See Also

[runit(8)](https://github.com/madscientist42/runit/wiki/runit), [runit-init(8)](https://github.com/madscientist42/runit/wiki/runit-init), [runsvchdir(8)](https://github.com/madscientist42/runit/wiki/runsvchdir), [sv(8)](https://github.com/madscientist42/runit/wiki/sv), [runsv(8)](https://github.com/madscientist42/runit/wiki/runsv), [chpst(8)](https://github.com/madscientist42/runit/wiki/chpst), [utmpset(8)](https://github.com/madscientist42/runit/wiki/utmpset), [svlogd(8)](https://github.com/madscientist42/runit/wiki/svlogd)

## Authors

Gerrit Pape <pape@smarden.org>  
Frank Earl <linusti@gmail.com>