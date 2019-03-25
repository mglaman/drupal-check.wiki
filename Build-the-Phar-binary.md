The Phar binary is built on TravisCI for each release and uploaded to GitHub. These instructions are provided for you to build the Phar locally.

The Phar is built using [humbug/box](https://github.com/humbug/box). See their installation instructions: https://github.com/humbug/box/blob/master/doc/installation.md

All you have to do is then run the following command to generate a Phar.

```
box compile
```