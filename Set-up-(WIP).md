## Create a new rails app

```sh
cd ~/src
ruby -v
gem install rails
rails -v
rails new docker-rails-practice --skip-test --skip-bundle --webpack=stimulus
```

## Add `Dockerfile` and `docker-compose.yml` files etc

## Tweak config for webpacker

- https://github.com/rails/webpacker/blob/master/docs/docker.md
- https://github.com/rails/webpacker/issues/1374
- https://github.com/rails/webpacker/issues/506
- https://github.com/rails/webpacker/issues/2171