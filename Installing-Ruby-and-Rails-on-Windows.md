In this section we'll be installing and configuring Ruby and Ruby on Rails on a window box.

## 1) Install git

Download `git` for windows from https://git-scm.com/download/win and configure your personal author account:

```
git config --global color.ui true
git config --global user.name "YOUR NAME"
git config --global user.email "YOUR@EMAIL.com"
ssh-keygen -t rsa -b 4096 -C "YOUR@EMAIL.com"
```
## 2) Rubyinstaller 

Download and run the `Rubyinstaller` tool from https://rubyinstaller.org/.

Confirm your installation by running:

```
C:\> ruby -v
```

## 3) Install Ruby on Rails

We'll be installing RoR via `RubyGems`:

```
C:\> gem install rails
```

Installation can be confirmed by running:

```
C:\> rails --version
```

## 4) Install SQLite

For quickly prototyping this app we'll be using Rails' default suggestion, by going to: https://www.sqlite.org/download.html

