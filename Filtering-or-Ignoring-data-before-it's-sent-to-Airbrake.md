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
  config.api_key      = '1234567890abcdef'
  config.ignore.delete("ActiveRecord::RecordNotFound")
end
```

#### Ignore a specific error
To ignore errors in addition to those, specify their names in your Airbrake
configuration block.
```ruby
Airbrake.configure do |config|
  config.api_key      = '1234567890abcdef'
  config.ignore       << "ActiveRecord::IgnoreThisError"
end
```
Here is an example using `SignalException`
<script type="text/javascript" src="https://asciinema.org/a/19441.js" id="asciicast-19441" async></script>

To ignore *only* certain errors (and override the defaults), use the #ignore_only attribute.
```ruby
Airbrake.configure do |config|
  config.api_key      = '1234567890abcdef'
  config.ignore_only  = ["ActiveRecord::IgnoreThisError"] # or [] to ignore no exceptions.
end
```

#### Ignore By User Agents
To ignore certain user agents, add in the #ignore_user_agent attribute as a
string or regexp:
```ruby
Airbrake.configure do |config|
  config.api_key      = '1234567890abcdef'
  config.ignore_user_agent  << /Ignored/
  config.ignore_user_agent << 'IgnoredUserAgent'
end
```

#### Ignore by Custom Conditions
To ignore exceptions based on other conditions, use #ignore_by_filter:
```ruby
Airbrake.configure do |config|
  config.api_key      = '1234567890abcdef'
  config.ignore_by_filter do |exception_data|
    true if exception_data[:error_class] == "RuntimeError"
  end
end
```

#### Filter out sensitive data from params
To replace sensitive information sent to the Airbrake service with [FILTERED] use #params_filters:
```ruby
Airbrake.configure do |config|
  config.api_key      = '1234567890abcdef'
  config.params_filters << "credit_card_number"
end
```

Note that, when rescuing exceptions within an ActionController method,
airbrake will reuse filters specified by #filter_parameter_logging.