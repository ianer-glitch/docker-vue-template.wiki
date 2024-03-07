# docker-vue-template-createApp

Creating a project :

- Inside the createApp directory:

![Untitled](docker-vue-template-createApp%20beeb661195ad481598b27189a092e5a6/Untitled.png)

There’s no project at this point so the docker file will be used for get a node image and persist the container’s lifetime, so we can access it to create de project:

*dev.dockertfile:*

![Untitled](docker-vue-template-createApp%20beeb661195ad481598b27189a092e5a6/Untitled%201.png)

*dev.docker-compose.yml*

![Untitled](docker-vue-template-createApp%20beeb661195ad481598b27189a092e5a6/Untitled%202.png)

We are going to up this node image and attach a shell to create the project, it’s gone work because the node in the container will create the project in the shared volume.

- inside the createApp directory, run this command :

```bash
docker compose -f dev.docker-compose.yml up -d #run container

```

```jsx
 docker compose -f dev.docker-compose.yml  exec vue-app sh # create a shell in container
```

- inside  the container, configure a vue app normally, like the documentation : [https://github.com/vuejs/create-vue](https://github.com/vuejs/create-vue)

```jsx
npm create  vue@latest .
```

 - this dot means that we are creating the project directly in vue directory, without creating a sub folder.

![Untitled](docker-vue-template-createApp%20beeb661195ad481598b27189a092e5a6/Untitled%203.png)

```jsx
exit # close container shell
```

- Now you have a vue projects inside the vue directory:

![Untitled](docker-vue-template-createApp%20beeb661195ad481598b27189a092e5a6/Untitled%204.png)

- to run comands in vue using the container we can use:

```jsx
docker compose -f dev.docker-compose.yml up -d #run container
```

- to interact with the node container:

```jsx
docker compose -f dev.docker-compose.yml  exec vue-app  <comand>
```

- install project dependencies:

```jsx
docker compose -f dev.docker-compose.yml  exec vue-app npm installsudo docker compose -f dev.docker-compose.yml  exec vue-app  npm run dev
```

- run project:

```jsx
docker compose -f dev.docker-compose.yml  exec vue-app  npm run devsudo docker compose -f dev.docker-compose.yml  exec vue-app  npm run dev
```

- if you see vite like this, the project was successfully created

![Untitled](docker-vue-template-createApp%20beeb661195ad481598b27189a092e5a6/Untitled%205.png)

but this is not gonna work, we need to configure the project for development.

pleas copy *createApp/vue folder* to existingApp

```jsx
cp -r  vue/ ../existingApp/
```

now refer to dockerizing a existing vue project for development guide.