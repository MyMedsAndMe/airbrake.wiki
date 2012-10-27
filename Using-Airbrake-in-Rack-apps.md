In order to use airbrake in a non-Rails rack app, just load
airbrake, configure your API key, and use the Airbrake::Rack
middleware:

    require 'rack'
    require 'airbrake'

    Airbrake.configure do |config|
      config.api_key = 'my_api_key'
    end

    app = Rack::Builder.app do
      run lambda { |env| raise "Rack down" }
    end
    
    use Airbrake::Rack
    run app