# Serve a static page with Apache and Docker

[![Build and Push Docker Image](https://github.com/Yeswant0106/cloud-native-application/actions/workflows/build-docker-image.yml/badge.svg?branch=main)](https://github.com/Yeswant0106/cloud-native-application/actions/workflows/build-docker-image.yml)

This example packages [index.html](index.html) in an Apache HTTP Server image. The [Dockerfile](Dockerfile) copies the page into the Apache document root and declares container port 80.

## Run locally

Start Docker, then run these commands with Git and the Docker CLI installed.

```sh
git clone https://github.com/Yeswant0106/cloud-native-application.git
cd cloud-native-application
docker build -t apache-welcome .
docker run --rm -p 127.0.0.1:8080:80 apache-welcome
```

Open [localhost on port 8080](http://127.0.0.1:8080). You should see **Welcome to My Web App!**

Press Ctrl+C to stop the server. To try a change, edit the heading in index.html, rebuild the image and rerun the container. The build copies the page into the image, so refreshing alone will show the old version.


## Continuous integration

Pull requests to main build the image and check the heading over HTTP. Pushes to main also publish to 0252006/myapp with the commit SHA as the tag. Publishing requires DOCKER_USERNAME and DOCKER_PASSWORD in GitHub Actions secrets.
