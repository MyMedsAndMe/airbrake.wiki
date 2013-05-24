Use this to include Airbrake in a Sinatra app:
```ruby
require 'sinatra'
require 'airbrake'

configure :production do
  Airbrake.configure do |config|
    config.api_key = "API-KEY"
  end
  use Airbrake::Rack
  enable :raise_errors
end

get '/' do
  raise "Sinatra has left the building"
end
```