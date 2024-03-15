# Dockerizing an App

## Dockerizing for development

The key for use a vue app in a container is share volumes between the host and container.

so all the files from project are shared between it.

- Add *dev.dockerfile.dev* , *dev.docker-compose.yml* and *.dockerignore*
    - *dev.dockerfile:* has all configurations to build for development
    
    ![Untitled](Dockerizing%20an%20App%208abaa37330a547eebc113a896ca07041/Untitled.png)
    
    - *dev.docker-compose.yml*: **configuration about the images and volumes from project
    
    ![Untitled](Dockerizing%20an%20App%208abaa37330a547eebc113a896ca07041/Untitled%201.png)
    
    - .*dockerignore*: tells docker which files it has to ignore for build and usage for development
    
    ![Untitled](Dockerizing%20an%20App%208abaa37330a547eebc113a896ca07041/Untitled%202.png)
    

### Usage for Development

We need to up the container app and apply commands to node in container.

- up the container:

```bash
sudo docker compose -f dev.docker-compose.yml up -d --build
```

- install dependencies:

```bash
sudo docker compose -f dev.docker-compose.yml exec vue-app npm install
```

- run the project

```bash
sudo docker compose -f dev.docker-compose.yml exec vue-app npm run dev
```

- down the container

```bash
sudo docker compose -f dev.docker-compose.yml down
```

- use *dev.bash* as a shortcut:

```bash
sudo ./dev.bash npm run dev
```

### Configure auto reload

using inside the containers means that we need ensure that Vite's port match the container port and force the server to reload in case of changes

- Add these lines to *vite.config.ts*:

```bash
 server:{
		// host true ensure that we can acess the app from outside container
    host:true,
    port:8000,
    // usePolling will ensure that node's auto reload gonna work.
    watch:{
      usePolling:true
    }
  },

  preview:{
    port:8000
  },
```

- your *vite.config.ts* should look like this:

![Untitled](Dockerizing%20an%20App%208abaa37330a547eebc113a896ca07041/Untitled%203.png)

## Dockerizing for production

we will use nginx to run our app, more info in [https://v2.vuejs.org/v2/cookbook/dockerize-vuejs-app](https://v2.vuejs.org/v2/cookbook/dockerize-vuejs-app)

- Add prod.dockerfile to your project root directory:
    
    ![Untitled](Dockerizing%20an%20App%208abaa37330a547eebc113a896ca07041/Untitled%204.png)
    

- build image:

```bash
sudo docker build -f prod.dockerfile . -t prodbuild
```

- run image

```bash
sudo docker  run -d -p 80:80  prodbuild
```