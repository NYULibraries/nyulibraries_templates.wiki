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

6. Copy the apache config that the installer outputted and insert into your passenger config:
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