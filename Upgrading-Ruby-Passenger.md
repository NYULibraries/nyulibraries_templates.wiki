1. Update `rvm`:
```
rvm get stable
```

2. Install desired ruby version:
```
rvm install $RUBY_VERSION
```

3. Ensure you're using the newly installed ruby:
```
ruby -v
```

4. Install bundler and passenger:
```
gem install bundler passenger --no-ri --no-rdoc
```

5. Install passenger module for apache:
```
passenger-install-apache2-module 
```

6. The installer should have outputted apache config like so:
```
LoadModule passenger_module /apps/wsops/.rvm/gems/ruby-$RUBY_VERSION/gems/passenger-$PASSENGER_VERSION/buildout/apache2/mod_passenger.so
   <IfModule mod_passenger.c>
     PassengerRoot /apps/wsops/.rvm/gems/ruby-$RUBY_VERSION/gems/passenger-$PASSENGER_VERSION
     PassengerDefaultRuby /apps/wsops/.rvm/gems/ruby-$RUBY_VERSION/wrappers/ruby
   </IfModule>
```
Insert this into your passenger config (replacing old config for previous versions):
```
sudoedit /etc/httpd/conf.d/passenger.conf
```

7. Check your apache conf
```
sudo /sbin/service httpd configtest
```

8. Deploy your application code

9. Restart apache
```
sudo /sbin/service httpd restart
```