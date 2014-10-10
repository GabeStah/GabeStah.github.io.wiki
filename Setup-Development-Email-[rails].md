Install [mailcatcher](https://github.com/sj26/mailcatcher) gem.

1. `gem install mailcatcher`
2. `mailcatcher`
3. Go to http://localhost:1080.
4. Set `action_mailer` settings in `config/environments/development.rb`:

```ruby
config.action_mailer.default_url_options = { host: 'localhost:3000' }
config.action_mailer.delivery_method = :smtp
config.action_mailer.smtp_settings = { :address => "localhost", :port => 1025 }
```