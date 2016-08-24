**END OF SUPPORT WARNING: On November 24, 2016 Airbrake v4 won't be supported anymore and this wiki will be deleted. Read more & discuss: https://github.com/airbrake/airbrake/issues/596**

**DEPRECATION WARNING: The information presented on this page is related to _Airbrake v4_ only. If you seek for information for _Airbrake v5_, please refer to our [README](https://github.com/airbrake/airbrake/blob/master/README.md)!**

There is an undocumented dependency in `activesupport` where the `i18n` gem is
required only if the core classes extensions are used (`active_support/core_ext`). 
This can lead to a confusing `LoadError` exception when using Airbrake. Until 
this is fixed in `activesupport` the workaround is to add `i18n` to the Gemfile 
for your Sinatra/Rack/pure ruby application:

```ruby
gem 'i18n'
gem 'airbrake'
```