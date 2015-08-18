Rails bundle issues:
For mysql2 gem error
sudo apt-get install libmysql-ruby libmysqlclient-dev
sudo apt-get install libmysqlclient-dev

For Curb error
sudo apt-get install libcurl4-openssl-dev


For PG restore
pg_restore -U db_user -n public -c -1 -d db_name 123.dump

devise
Devise.token_generator.digest(User, :confirmation_token, encrypted_token) = decrypted token


<b>Nice articles</b>
Design Patterns in Ruby: Observer, Singleton
http://www.sitepoint.com/design-patterns-in-ruby-observer-singleton/

Does ruby have real multi threading
http://stackoverflow.com/a/57802/1124639

GIL - Global Interpreter Lock
http://www.jstorimer.com/blogs/workingwithcode/8085491-nobody-understands-the-gil
http://www.jstorimer.com/blogs/workingwithcode/8100871-nobody-understands-the-gil-part-2-implementation