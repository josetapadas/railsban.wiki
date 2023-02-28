In this section we'll be installing and configuring Ruby and Ruby on Rails on a Debian based Linux box.

## 1) Configuring git

First please be sure you have git installed and as well configured:

```
git config --global color.ui true
git config --global user.name "YOUR NAME"
git config --global user.email "YOUR@EMAIL.com"
ssh-keygen -t rsa -b 4096 -C "YOUR@EMAIL.com"
```

## 2) Installing Ruby

The first step is to install some dependencies:

```
sudo apt install curl
curl -sL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
curl -sS https://dl.yarnpkg.com/debian/pubkey.gpg | sudo apt-key add -
echo "deb https://dl.yarnpkg.com/debian/ stable main" | sudo tee /etc/apt/sources.list.d/yarn.list

sudo apt-get update
sudo apt-get install git-core zlib1g-dev build-essential libssl-dev libreadline-dev libyaml-dev libsqlite3-dev sqlite3 libxml2-dev libxslt1-dev libcurl4-openssl-dev software-properties-common libffi-dev nodejs yarn
```

Then we can proceed installing a Ruby version manager called `rbenv`:

```
cd
git clone https://github.com/rbenv/rbenv.git ~/.rbenv
echo 'export PATH="$HOME/.rbenv/bin:$PATH"' >> ~/.bashrc
echo 'eval "$(rbenv init -)"' >> ~/.bashrc
exec $SHELL

git clone https://github.com/rbenv/ruby-build.git ~/.rbenv/plugins/ruby-build
echo 'export PATH="$HOME/.rbenv/plugins/ruby-build/bin:$PATH"' >> ~/.bashrc
exec $SHELL
```

And install a Ruby version of choice, in our case 3.2.0:

```
rbenv install 3.2.0
rbenv global 3.2.0
```

The installation can be confirmed by running:

```
$ ruby -v
```

We will as well install `bundler` to manage our dependencies:

```
$ gem install bundler
```

## 3) Installing Rails

We will install rails via via RubyGems:

```
$ gem install rails -v 7.0.4
```

Installation can be confirmed by running:

```
$ rails -v
```

## 4) Installing the dev database

For the purpose of this workshop we'll be using Rails default dev suggestion for a database, `SQLite`:

```
$ sudo apt install sqlite3
```


