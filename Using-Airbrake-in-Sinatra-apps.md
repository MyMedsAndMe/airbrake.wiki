Use this to include Airbrake in a Sinatra app:
```ruby
require 'sinatra'
require 'airbrake'

Airbrake.configure do |config|
  config.api_key = 'my api key'
end

use Airbrake::Sinatra

get '/' do
  raise "Sinatra has left the building"
end
```