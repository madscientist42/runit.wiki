## Name

utmpset - logout a line from utmp and wtmp file

## Synopsis

utmpset [ -w ] line

## Description

The utmpset program modifies the user accounting database utmp(5) and optionally wtmp(5) to indicate that the user on the terminal line has logged out.

Ordinary init(8) processes handle utmp file records for local login accounting. The runit(8) program doesn’t include code to update the utmp file, the getty(8) processes are handled the same as all other services.

To enable local login accounting, add utmpset to the getty(8) finish scripts, e.g.:

> $ cat /service/getty-5/finish
> \#!/bin/sh
> exec utmpset -w tty5
> $

## Options

-w  
wtmp. Additionally to the utmp file, write an empty record for line to the wtmp file.
Exit Codes

utmpset returns 111 on error, 1 on wrong usage, 0 in all other cases.

## See Also

[runit(8)](https://github.com/madscientist42/runit/wiki/runit), [runit-init(8)](https://github.com/madscientist42/runit/wiki/runit-init),[runsvdir(8)](https://github.com/madscientist42/runit/wiki/runsvdir), [runsvchdir(8)](https://github.com/madscientist42/runit/wiki/runsvdir), [sv(8)](https://github.com/madscientist42/runit/wiki/sv), [runsv(8)](https://github.com/madscientist42/runit/wiki/runsv), [chpst(8)](https://github.com/madscientist42/runit/wiki/chpst), [svlogd(8)](https://github.com/madscientist42/runit/wiki/svlogd)

## Authors

Gerrit Pape <pape@smarden.org>
Frank Earl <linusti@gmail.com>

