To run the test suite on your machine follow these steps:

```
git clone git@github.com:pioz/chess.git
cd ./ext
ruby extconf.rb
make
cd ..
bundle install
bundle exec rake test
```