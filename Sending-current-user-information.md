Airbrake provides information about the current logged in user, so you
can easily determine the user who experienced the error in your app.

It uses `current_user` and `current_member` to identify the
authenticated user, where `current_user` takes precendence.

If you use different naming, please add the following lines to your
controller:
```ruby
alias_method :current_duck, :current_user
helper_method :current_duck
```
Voila! You'll get information about a duck that experienced a crash of
your app.

By default Airbrake collects just ID-s but you can collect other attributes:
* name
* username
* email

You can also customize attributes that will be collected

For example, with this configuration you will collect id and name of user that experienced the error:
```ruby
Airbrake.configure do |config|
  # ...
  # collect only user ids
  config.user_attributes = [:id, :name] # ["id"] also works
end
```