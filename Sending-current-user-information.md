Airbrake provides information about the current logged in user, so you
can easily determine the user who experienced the error in your app.

It uses `current_user` and `current_member` to identify the
authenticated user, where `current_user` takes precendence.

If you use different naming, please add the following lines to your
controller:
```ruby
alias_method :current_user, :current_duck
helper_method :current_duck
```
Voila! You'll get information about a duck that experienced a crash of
your app.

By default Airbrake collects just ID-s but you can collect other attributes:
* name
* username
* email

Note that you can customize user attributes that you want to collect, but only the ones listed above are allowed.

For example, with this configuration you will collect id and name of user that experienced the error:
```ruby
Airbrake.configure do |config|
  # ...
  # collect only user ids
  config.user_attributes = [:id, :name] # ["id"] also works
end
```