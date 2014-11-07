Paying Airbrake plans support the ability to track deployments of your application in Airbrake.
By notifying Airbrake of your application deployments, all errors are resolved when a deploy occurs,
so that you'll be notified again about any errors that reoccur after a deployment.

Additionally, it's possible to review the errors in Airbrake that occurred before and after a deploy.

When Airbrake is installed as a gem, you need to add: 

#### Capistrano 2 ####

```ruby
# deploy.rb
require 'airbrake/capistrano'
```

#### Capistrano 3 ####

```ruby 
# Capfile
require 'airbrake/capistrano3'

# deploy.rb
after 'deploy:finished', 'airbrake:deploy'
```

If you don't use Capistrano, then you can use the following rake task from your
deployment process to notify Airbrake:

    $ rake airbrake:deploy TO=#{rails_env} REVISION=#{current_revision} REPO=#{repository} USER=#{local_user}

You can also use [Airbrake executable](https://github.com/airbrake/airbrake/wiki/Airbrake-executable) to notify your Airbrake app of the deployment:
```bash
$ airbrake deploy -k YOUR_API_KEY
```