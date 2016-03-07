## Run a system update
* `sudo apt-get update && sudo apt-get upgrade`

## Ruby, Git, Rails, PostgreSQL
* [Do this](https://gorails.com/setup/ubuntu/14.04), but skip the "Setting Up MySQL" and "Final Steps" sections because we'll be using PostgreSQL/we haven't cloned the repo yet

## Clone repo, install dependancies
* Clone the repo `git clone git@github.com:TheMichaelHu/vsaBingo.git`, if you followed the instructions from above, SSH should already be set up
* Follow the instructions in the README to make your "vsa_bingo_development" table and install gems and whatnot

## Websocket stuff
* Install Redis, a data structure server we use to do (Pub/Sub)[http://redis.io/topics/pubsub] messaging
1. Add the repo to your packages `sudo add-apt-repository ppa:chris-lea/redis-server`
2. Do the thing, ZhuLi `sudo apt-get update && sudo apt-get install redis-server`
* Start Redis `redis-server &` (the `&` makes it a background process)
* If you installed all your gems, you should be able to start the websocket server `bundle exec rake websocket_rails:start_server`

## You are ready, young padawan
* Start the rails server `rails s`