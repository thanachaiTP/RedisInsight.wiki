## Build
### Create docker image
> To be used for development purposes only

There are 2 different docker images available:

* Image with API and UI
* Image with API only

**Build Docker image with UI**

`docker build .`

Image exposes 5000 port

API docs - /api/docs

Main UI - /

Example:

`docker build -t redisinsight .`

`docker run -p 5000:5000 -d --cap-add ipc_lock redisinsight`

Then API docs and main UI should be available on http://localhost:5000/api/docs and http://localhost:5000/.

Build Docker with API only
Image exposes 5000 port

API docs - /api/docs

Example:

`docker build -f api.Dockerfile -t api.redisinsight .`

`docker run -p 5000:5000 -d --cap-add ipc_lock api.redisinsight`

Then API docs and main UI should be available on http://localhost:5000/api/docs.


### From Docker-compose
Example:

`docker-compose build`

`docker-compose up -d`
