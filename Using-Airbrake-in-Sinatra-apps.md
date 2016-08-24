**END OF SUPPORT WARNING: On November 24, 2016 Airbrake v4 won't be supported anymore and this wiki will be deleted. Read more & discuss: https://github.com/airbrake/airbrake/issues/596**

**DEPRECATION WARNING: The information presented on this page is related to _Airbrake v4_ only. If you seek for information for _Airbrake v5_, please refer to our [README](https://github.com/airbrake/airbrake/blob/master/README.md)!**

Use this to include Airbrake in a Sinatra app:
```ruby
require 'sinatra'
require 'airbrake'

configure :production do
  Airbrake.configure do |config|
    config.api_key = "API-KEY"
  end
  use Airbrake::Sinatra
end

get '/' do
  raise "Sinatra has left the building"
end
```

NOTE: To get this working in development, you'll need to add `config.development_environments = []` inside the `Airbrake.configure` block.
