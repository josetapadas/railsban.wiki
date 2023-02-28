In this section we'll be installing and configuring Ruby and Ruby on Rails on macOS.

## 1) Configuring git

First please be sure you have git installed and as well configured:

```
git config --global color.ui true
git config --global user.name "YOUR NAME"
git config --global user.email "YOUR@EMAIL.com"
ssh-keygen -t rsa -b 4096 -C "YOUR@EMAIL.com"
```

## 2) Install Homebrew

We are going to use the homebrew package manager to install all the required tools:

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

## 3) Install Ruby

Then we can proceed installing a Ruby version manager called `rbenv`:

```
brew install rbenv ruby-build
```

We can add `rbenv` to bash so that it loads every time you open a terminal:

```
echo 'if which rbenv > /dev/null; then eval "$(rbenv init -)"; fi' >> ~/.bashrc
source ~/.bashrc
```

We can then proceed on actually installing Ruby by running:

```
rbenv install 3.2.0
rbenv global 3.2.0
```

The installation can be confirmed by running:

```
ruby -v
```

## 4) Installing Ruby on Rails

Installing Rails is as simple as running the following command in your Terminal:

```
gem install rails -v 7.0.4
```

Rails is now installed, but in order for us to use the rails executable, we need to tell `rbenv` to find it:

```
rbenv rehash
```

And now we can verify Rails is installed:

```
rails -v
```

## 5) Install dev database

We are going to be using `sqlite` as our dev database, so we can proceed on installing it by running:

```
brew install sqlite3
```