When your user experiences error using your application, it gets sent to
Airbrake server. This introduces a considerable latency in the response. 

Asynchronous notification sending deals with this problem. Airbrake uses 
[girl_friday](https://github.com/mperham/girl_friday) to achieve this
. (kudos to **@mperham**)

It's disabled by default and you can enable it in your Airbrake
configuration.
```ruby
Airbrake.configure do |config|
  # ...
  config.async = true
end
```
*Note that this feature is enabled with JRuby 1.6+, Rubinius 2.0+ and*
*Ruby 1.9+. It does not support Ruby 1.8 because of its poor threading*
*support.*

For implementing custom asynchronous notice delivery, send a block to `config.async`. It
receives `notice` param. Pass it to `Airbrake.sender.send_to_airbrake` method
to do actual delivery. In this way it's possible to move Airbrake notification
even in background worker(e.g. Resque or Sidekiq).
```ruby
# Thread-based asynchronous send
Airbrake.configure do |config|
  # ...
  config.async do |notice|
    Thread.new { Airbrake.sender.send_to_airbrake(notice) }
  end
end

# Resque-like configuration
Airbrake.configure do |config|
  # ...
  config.async do |notice|
    Resque.enqueue(AirbrakeDeliveryWorker, notice)
  end
end
```