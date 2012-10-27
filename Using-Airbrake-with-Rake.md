Do you want Airbrake to report exceptions that happen inside a rake task?
```ruby
Airbrake.configure do |config|
  # ...
  config.rescue_rake_exceptions = true
end
```