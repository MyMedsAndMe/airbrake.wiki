Using airbrake in a Sinatra app is just like a Rack app:
```ruby
require 'sinatra'
require 'airbrake'

Airbrake.configure do |config|
  config.api_key = 'my api key'
  config.environment_name = ENV['RACK_ENV']  #airbrake does not simply assume your environment name
end

use Airbrake::Rack

get '/' do
  raise "Sinatra has left the building"
end
```