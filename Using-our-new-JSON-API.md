*This feature is available to you only if you've switched to the new Airbrake V2 API. You can find out how to do that [here](http://help.airbrake.io/kb/accounts-2/introducing-airbrake-v2).*

We are providing a new JSON API, available at **collect.airbrake.io**. To use it, you must provide the *PROJECT_ID* and the *API_KEY*, otherwise we will fallback to the old XML API.

This is how your `airbrake.rb` should look like:

```ruby
Airbrake.configure do |config|
  config.api_key = "my_api_key1234567"   # 
  config.project_id = 12345              # can also be string
  config.host = "collect.airbrake.io"    # switching to new endpoint
end
```

