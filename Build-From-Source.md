The Phar binary is built on TravisCI for each release and uploaded to GitHub. These instructions are provided for you to build the Phar locally.

The Phar is built using [humbug/box](https://github.com/humbug/box). See their installation instructions: https://github.com/humbug/box/blob/master/doc/installation.md

Next, clone the repo and install dependencies:

```
git clone https://github.com/mglaman/drupal-check.git
cd drupal-check
composer install --prefer-dist
```

Last, build the phar:

```
box -v
```

You should now see a `drupal-check.phar` file in the root of the repository.