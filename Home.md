Welcome to the pubannotation wiki!

# Setup
After cloning this repository, you need to do the following setup commands.

## Install gems
`bundle install`

##Create tables
`rake db:migrate` 
This command will update db/schema.rb, then commit the change.

##Running delayed_job worker
`RAILS_ENV=production script/delayed_job start`
