``` ruby
rails new role_test -d mysql
cd role_test/
```

**Gemfile**

``` ruby
gem 'the_role'
```

**$ bundle install**

``` ruby
rake the_role_engine:install:migrations
rails g model role --migration=false
rails g model user login:string username:string role_id:integer
rails g scaffold page title:string content:text user_id:integer
```

**config/database.yml**

``` ruby
development:
  adapter: mysql2
  database: role_test_dev
  host: localhost
  username: root
  password: qwerty
  encoding: utf8
  timeout: 5000

production:
  adapter: mysql2
  database: role_test_pro
  host: localhost
  username: root
  password: qwerty
  encoding: utf8
  timeout: 5000
```

``` ruby
rake db:create && rake db:migrate
rake db:roles:create
```


**$ rails c**

``` ruby
> u = User.new(:login=>'tester', :username => 'John Black')
> u.save
> u.role = Role.where(:name => :demo).first
> u.save

> u.has_role? :pages, :show
  => true
> u.has_role? :pages, :edit
  => true
> u.has_role? :pages, :update
  => false
> u.has_role? :pages, :delete
  => false
> u.admin?
  => false
> u.moderator? :pages
  => false

page = Page.new :title => 'test page', :content => 'some content'
page.save

u.owner? page
  => false

page.user_id = u.id
page.save

u.owner? page
  => true
```