**END OF SUPPORT WARNING: On November 24, 2016 Airbrake v4 won't be supported anymore and this wiki will be deleted. Read more & discuss: https://github.com/airbrake/airbrake/issues/596**

**DEPRECATION WARNING: The information presented on this page is related to _Airbrake v4_ only. If you seek for information for _Airbrake v5_, please refer to our [README](https://github.com/airbrake/airbrake/blob/master/README.md)!**

You can specify a whitelist of errors that Airbrake will not report on. Use
this feature when you are so apathetic to certain errors that you don't want
them even logged.

This filter will only be applied to automatic notifications, not manual
notifications (when #notify is called directly).

#### Defaults
Airbrake ignores the following exceptions by default:
```ruby
ActiveRecord::RecordNotFound
ActionController::RoutingError
ActionController::InvalidAuthenticityToken
CGI::Session::CookieStore::TamperedWithCookie
ActionController::UnknownAction
ActionController::UnknownHttpMethod
AbstractController::ActionNotFound
Mongoid::Errors::DocumentNotFound
```

#### Adjust Defaults: Remove and Add Error Classes
To remove one of these from the ignore list:
```ruby
Airbrake.configure do |config|
  config.api_key = '1234567890abcdef'
  config.ignore.delete("ActiveRecord::RecordNotFound")
end
```

#### Ignore a specific error
To ignore errors in addition to those, specify their names in your Airbrake
configuration block.
```ruby
Airbrake.configure do |config|
  config.api_key = '1234567890abcdef'
  config.ignore << "ActiveRecord::IgnoreThisError"
end
```
Here is an example using `SignalException`
[![asciicast](https://asciinema.org/a/19441.png)](https://asciinema.org/a/19441)

To ignore *only* certain errors (and override the defaults), use the #ignore_only attribute.
```ruby
Airbrake.configure do |config|
  config.api_key = '1234567890abcdef'
  config.ignore_only = ["ActiveRecord::IgnoreThisError"] # or [] to ignore no exceptions.
end
```

#### Ignore By User Agents
To ignore certain user agents, add in the #ignore_user_agent attribute as a
string or regexp:
```ruby
Airbrake.configure do |config|
  config.api_key = '1234567890abcdef'
  config.ignore_user_agent << /Ignored/
  config.ignore_user_agent << 'IgnoredUserAgent'
end
```

#### Ignore by Custom Conditions
To ignore exceptions based on other conditions, use #ignore_by_filter:
```ruby
Airbrake.configure do |config|
  config.api_key = '1234567890abcdef'
  config.ignore_by_filter do |exception_data|
    true if exception_data[:error_class] == "RuntimeError"
  end
end
```