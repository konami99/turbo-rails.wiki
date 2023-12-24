Welcome to the turbo-rails wiki!

docker exec -it -u root

docker buildx build . -t turbo-rails

docker run -p 3000:3000 -e RAILS_MASTER_KEY=$(cat config/master.key) --rm turbo-rails

bin/rails test:system

bin/rails test:all