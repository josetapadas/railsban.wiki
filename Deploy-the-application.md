## 1) Use Postgres on Heroku

As we cannot use sqlite3 in Heroku we will be using Postgres. In order to do so we add it as a `production` dependacy on our _Gemfile_:

```
group :production do
  gem "pg"
end
```

And we configure it for production to use the environment variables Heroku is expecting to set at _config/database.yml_:

```
(...)
production:
  <<: *default
  adapter: postgresql
  database: db/production.sqlite3
  encoding: unicode
  username: <%= ENV['POSTGRESQL_USERNAME'] %>
  password: <%= ENV['POSTGRESQL_PASSWORD'] %>
  database: <%= ENV['POSTGRESQL_DATABASE'] %>
  host: <%= ENV['POSTGRESQL_ADDRESS'] %>  
  pool: 5
  port: 5432
```

We must then commit and push these changes.

## 2) Creating and deploying the application

First we must create our application and connect our GitHub repo at https://dashboard.heroku.com/new-app:

<img width="1624" alt="image" src="https://user-images.githubusercontent.com/2318265/222020109-e971321c-b5bd-4ee1-8c03-2c7a87d644ec.png">

After our application is deployed we must then execute the migrations by running on the commandline:

```
heroku run rails db:migrate --app railsban
```

This will provide you the same output we've seen locally:

```
Running rails db:migrate on ⬢ railsban... up, run.9973 (Basic)
I, [2023-03-01T01:19:32.009279 #2]  INFO -- : Migrating to CreateCards (20230226101541)
== 20230226101541 CreateCards: migrating ======================================
-- create_table(:cards)
   -> 0.0098s
== 20230226101541 CreateCards: migrated (0.0099s) =============================

I, [2023-03-01T01:19:32.034250 #2]  INFO -- : Migrating to CreateStatuses (20230226104754)
== 20230226104754 CreateStatuses: migrating ===================================
-- create_table(:statuses)
   -> 0.0107s
== 20230226104754 CreateStatuses: migrated (0.0107s) ==========================

I, [2023-03-01T01:19:32.048475 #2]  INFO -- : Migrating to AddCardsToStatus (20230226105240)
== 20230226105240 AddCardsToStatus: migrating =================================
-- add_column(:cards, :status_id, :integer)
   -> 0.0042s
-- add_index(:cards, :status_id)
   -> 0.0044s
== 20230226105240 AddCardsToStatus: migrated (0.0087s) ========================
```

Now we can access our application at https://railsban.herokuapp.com/


