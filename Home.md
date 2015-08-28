beforehand
- make rails image

procedure
- `rails new app -d mysql`
- (develope your application)
- write `Dockerfile` which runs rails app based on the above rails images
- write `docker-compose.yml` composing
  - rails app run via your `Dockerfile`
  - mysql run via official mysql image
- `docker-compose up`

on other environment
- clone the repo
- run `docker-compose up`