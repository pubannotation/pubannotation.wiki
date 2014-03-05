Welcome to the pubannotation wiki!

# Setup
After cloning this repository, you need to do the following setup commands.

## Install gems
`bundle install`

##Create tables
`rake db:migrate` 
This command will update db/schema.rb, then commit the change.

##Setup Devise gem
`rails generate devise:install`
This command will to overwrite config/initializers/devise.rb and config/locales/devise.en.yml.
DO NOT overwrite config/locales/devise.en.yml.

You can overwrite config/initializers/devise.rb and modify like below.

**Line 32, 123, 182**

`config.case_insensitive_keys = [ :email ] `  to  `config.case_insensitive_keys = [ :login ]`

**Line 138**

`config.password_length = 8..128`  to  `#config.password_length = 8..128`

##Running delayed_job worker
`RAILS_ENV=production script/delayed_job start`
