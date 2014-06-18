Welcome to the pubannotation wiki!

# Install

## Clone the repository
`git clone https://github.com/pubannotation/pubannotation.git`

## Install the gems
`bundle install`

##Setup the *Devise* gem
`rails generate devise:install`
This command will to overwrite config/initializers/devise.rb and config/locales/devise.en.yml.
DO NOT overwrite config/locales/devise.en.yml.

You can overwrite config/initializers/devise.rb and modify like below.

**Line 32, 123, 182**

`config.case_insensitive_keys = [ :email ] `  to  `config.case_insensitive_keys = [ :login ]`

**Line 138**

`config.password_length = 8..128`  to  `#config.password_length = 8..128`
##Create tables
`rake db:migrate` 
This command will update db/schema.rb, then commit the change.

##Launch the *delayed_job* worker
`RAILS_ENV=production script/delayed_job start`

##Launch the *PubAnnotation* server
`RAILS_ENV=production rails server`

##Backup
Edit config/backup/pubann_backup.rb
Refer to the following.
[Database - backup gem documentation](http://meskyanichi.github.io/backup/v3/databases/)

###Manual backup.
` backup perform -t pubann_backup --config_file '(rails_root)/config/backup/config.rb'`
Refer to the following
[Performing Backups](http://meskyanichi.github.io/backup/v3/performing-backups/)

###Cron backup with whenever gem
Edit config/shedule.rb
[Example schedule.rb file](https://github.com/javan/whenever#example-schedulerb-file)
Execute whenever command
`bundle exec whenever -i`