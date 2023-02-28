## 1) Creating our Rails app and installing the dependancies

Now that we have rails and ruby install we can create our application by running:

```
rails new railsban
```

This will create for us inside the `railsban/` folder our new application. We can move into that folder and install our dependencies:

```
bundle install --path vendor
```

This will guarantee that our project dependancies are installed inside the local `railsban/vendor` folder. We can then start our application by simply typing:

```
bundle exec rails s
```

This should output something like:

```
=> Booting Puma
=> Rails 7.0.4.2 application starting in development
=> Run `bin/rails server --help` for more startup options
Puma starting in single mode...
* Puma version: 5.6.5 (ruby 3.2.0-p0) ("Birdie's Version")
*  Min threads: 5
*  Max threads: 5
*  Environment: development
*          PID: 89299
* Listening on http://127.0.0.1:3000
* Listening on http://[::1]:3000
```


By accessing that endpoint we'll see our application:

<img width="1624" alt="image" src="https://user-images.githubusercontent.com/2318265/222009829-0a7383a0-862b-4024-af17-05960bb1a843.png">


## 2) Creating our first controller