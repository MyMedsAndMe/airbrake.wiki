**END OF SUPPORT WARNING: On November 24, 2016 Airbrake v4 won't be supported anymore and this wiki will be deleted. Read more & discuss: https://github.com/airbrake/airbrake/issues/596**

**DEPRECATION WARNING: The information presented on this page is related to _Airbrake v4_ only. If you seek for information for _Airbrake v5_, please refer to our [README](https://github.com/airbrake/airbrake/blob/master/README.md)!**

Airbrake provides information about the current logged in user, so you
can easily determine the user who experienced the error in your app.

It uses `current_user` and `current_member` to identify the
authenticated user, where `current_user` takes precedence.

If you use different naming, please add the following lines to your
controller:
```ruby
# make current_duck available as current_user
alias_method :current_user, :current_duck

# expose the current_user method to the view as a helper
helper_method :current_user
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