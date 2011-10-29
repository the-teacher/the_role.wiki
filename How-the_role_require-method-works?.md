```ruby
  def the_role_require
    the_role_access_denied unless current_user.has_role?(controller_name, action_name)
  end
```

**the_role_require** method based on **User#has_role?** method.

**controller_name** it's section of Role, and **action_name** it's a policy in section of Role.

For example for access to **pages#index** user should has Role, where **pages#index** is true.

```ruby
  def the_role_require
    the_role_access_denied unless current_user.has_role?(:pages, :index)
  end
```

Else user will be redirect with **the_role_access_denied** method