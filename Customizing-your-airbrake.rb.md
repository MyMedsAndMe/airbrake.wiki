## **A Basic airbrake.rb file should look at least like the following:**

```ruby
Airbrake.configure do |config|
  config.api_key = '********************************'
end
```

### Extra options are configured by adding extra lines to the above block

## Collect Errors from your Development Environment
```ruby
config.development_environments = []
```

You can also **Set a custom environment name**,
the default will be taken from Rails.env
you can overwrite this if it will be useful for your deployment.
```ruby
config.environment_name = "test"
```


## **Ignoring Errors certain types of errors**

Airbrake ignores the following exceptions by **default**
```ruby
AbstractController::ActionNotFound
ActiveRecord::RecordNotFound
ActionController::RoutingError
ActionController::InvalidAuthenticityToken
ActionController::UnknownAction
ActionController::UnknownHttpMethod
CGI::Session::CookieStore::TamperedWithCookie
```
<br/>
Ignore an error **In addition to The defaults**
```ruby
  config.ignore << "ActiveRecord::IgnoreThisError"
```
<br/>
Ignore **only certain errors** (and override the defaults)
```ruby
  config.ignore_only  = ["ActiveRecord::IgnoreThisError"]
```
<br/>
**Send Every Error** (and override the defaults)
```ruby
config.ignore_only  = []
```
<br/>
Ignore certain **user agents** as a string
```ruby
config.ignore_user_agent << 'IgnoredUserAgent'
```
<br/>
Ignore certain **user agents** as regex
```ruby
config.ignore_user_agent  << /IgnoredUserAgent/
```
<br/>
Ignore exceptions **based on conditions**
```ruby
config.ignore_by_filter do |exception_data|
  true if exception_data[:error_class] == "RuntimeError"
end
```
<br/>
To **replace sensitive information** sent to the Airbrake service with [FILTERED]
```ruby
config.params_filters << "credit_card_number"
```
<br/>

**Note that, when rescuing exceptions within an ActionController method
airbrake will reuse filters specified by #filter_parameter_logging.**