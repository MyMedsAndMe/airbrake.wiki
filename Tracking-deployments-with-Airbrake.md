**END OF SUPPORT WARNING: On November 24, 2016 Airbrake v4 won't be supported anymore and this wiki will be deleted. Read more & discuss: https://github.com/airbrake/airbrake/issues/596**

**DEPRECATION WARNING: The information presented on this page is related to _Airbrake v4_ only. If you seek for information for _Airbrake v5_, please refer to our [README](https://github.com/airbrake/airbrake/blob/master/README.md)!**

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

#### Curl a deploy
If you would like to track a deploy via curl you can do so:
Full details are in https://airbrake.io/docs/#deploys-v4

```sh
curl -X POST -H "Content-Type: application/json" -d '{"environment":"production","username":"john","repository":"https://github.com/airbrake/airbrake","revision":"38748467ea579e7ae64f7815452307c9d05e05c5","version":"v2.0"}' "https://airbrake.io/api/v4/projects/PROJECT_ID/deploys?key=PROJECT_KEY"
```

| Key	| Example |
---|---
environment     | production
username	| john
repository	| https://github.com/airbrake/airbrake
revision	| 38748467ea579e7ae64f7815452307c9d05e05c5
version	| v2.0