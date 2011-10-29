```ruby
  # before_filter :the_owner_require
  def the_owner_require
    the_role_access_denied unless current_user.owner?(@the_role_object)
  end
```

**the_owner_require** method based on **User#owner?** method.

**@the_role_object** it's a variable with object, possession of which we test.
**@the_role_object** for PagesController is **@page**, for ArticlesController is **@article** etc.

Owners are:

1. Administrators
2. Owner of the object **user.id == object.user_id**
3. Moderators of this section. Moderator of pages section (**@user.moderator?(:pages)** or **@user.has_role?(:moderator, :pages)**) is owner of every @page

If current_user is not owner, user will be redirect with **the_role_access_denied** method

You can set **@the_role_object** yourself. Just override private **the_role_object** method