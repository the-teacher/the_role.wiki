So, for developing you should to do this:

1. Clone dev project with Devise2 https://github.com/the-teacher/devise2_on_the_role
2. Clone TheRole gem https://github.com/the-teacher/the_role
3. Change Gemfile and include dev version of TheRole gem with local path

```ruby
gem 'the_role', :path => '/home/USER_NAME/path/to/the_role'
```

4. Change dir to **devise2_on_the_role**
5. bundle
6. create and setup config/database.yml

```ruby
development:
  adapter: mysql2
  encoding: utf8
  reconnect: false
  database: devise2_on_the_role_dev
  pool: 5
  username: USER_NAME
  password: PASS

test:
  adapter: mysql2
  encoding: utf8
  reconnect: false
  database: devise2_on_the_role_test
  pool: 5
  username: USER_NAME
  password: PASS
```

7. rake db:create:all
8. rake db:migrate
9. rake db:migrate RAILS_ENV=test
10. rake db:seed

#### RSPEC

**rspec --format documentation**

#### Start server and begin to develop

**rails s**