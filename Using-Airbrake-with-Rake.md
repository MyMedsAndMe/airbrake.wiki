Do you want Airbrake to report exceptions that happen inside a rake task?

```ruby
Airbrake.configure do |config|
  # ...
  config.rescue_rake_exceptions = true
end
```

Note: Airbrake must be loaded first to report exceptions. The easiest way to do this is to depend on the `:environment` task:

```ruby
task :do_something => :environment do
  take_risks
  maybe_raise_errors
end
```
