The Phar binary is built on TravisCI for each release and uploaded to GitHub. These instructions are provided for you to build the Phar locally.

The Phar is built using [humbug/box](https://github.com/humbug/box)

## macOS

Installation of Box with brew:

```
brew tap humbug/box
brew install box
box -v
```

Then

```
box compile
```