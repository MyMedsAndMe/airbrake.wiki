**END OF SUPPORT WARNING: On November 24, 2016 Airbrake v4 won't be supported anymore and this wiki will be deleted. Read more & discuss: https://github.com/airbrake/airbrake/issues/596**

**DEPRECATION WARNING: The information presented on this page is related to _Airbrake v4_ only. If you seek for information for _Airbrake v5_, please refer to our [README](https://github.com/airbrake/airbrake/blob/master/README.md)!**

When your user experiences an error using your application, it gets sent to the
Airbrake server. This introduces a considerable latency in the response. 

Asynchronous notification sending deals with this problem. Airbrake uses [sucker_punch](https://github.com/brandonhilkert/sucker_punch) (recommended) or [girl_friday](https://github.com/mperham/girl_friday) to achieve this. (kudos to **@brandonhilkert** and **@mperham**)

**Make sure you have sucker_punch or girl_friday installed if you want to use the default async behavior.**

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

To implement custom asynchronous notice delivery, send a block to `config.async`. It
receives a `notice` parameter. Pass it to the `Airbrake.sender.send_to_airbrake` method
to do the actual delivery. This way it's possible to move Airbrake notification
to a background worker (e.g. Resque or Sidekiq).

```ruby
# Use thread

Airbrake.configure do |config|
  # ...
  config.async do |notice|
    Thread.new { Airbrake.sender.send_to_airbrake(notice) }
  end
end

# Use Resque

Airbrake.configure do |config|
  # ...
  config.async do |notice|
    Resque.enqueue(AirbrakeDeliveryWorker, notice.to_xml)
  end
end

class AirbrakeDeliveryWorker
  @queue = :airbrake

  def self.perform(notice)
    Airbrake.sender.send_to_airbrake notice
  end
end

# Use Sidekiq

Airbrake.configure do |config|
  # ...
  config.async do |notice|
    AirbrakeDeliveryWorker.perform_async(notice.to_xml)
  end
end

class AirbrakeDeliveryWorker
  include Sidekiq::Worker
  include Airbrake

  def perform(notice)
    Airbrake.sender.send_to_airbrake notice
  end
end

# Use Delayed::Job

Airbrake.configure do |config|
  # ...
  config.async do |notice|
    Airbrake.sender.delay.send_to_airbrake(notice.to_xml)
  end
end

```