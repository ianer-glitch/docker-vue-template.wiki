# docker-vue-template-existingApp

before start , please paste your vue project inside the existingApp/vue folder withou subfolders,

the existing app directoy will be something like this:

![Untitled](docker-vue-template-existingApp%20ba6ebc1cfef246ec87d2282b74bfdd4d/Untitled.png)

- first, we need to configure a specific port for vite run , this will ensure that the container port exposure will work.
- in your viteconfig.ts or viteconfig.js add this lines:

```jsx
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

your vite file should look like this:

![Untitled](docker-vue-template-existingApp%20ba6ebc1cfef246ec87d2282b74bfdd4d/Untitled%201.png)

the server and preview ports must match in dockerfile.

existingApp/dev.dockerfile:

![Untitled](docker-vue-template-existingApp%20ba6ebc1cfef246ec87d2282b74bfdd4d/Untitled%202.png)

there are feel things going on here, we need to copy package.json to the container, then install the project dependencies there, we can’t copy dependencies from our host, because we will keep this project  platform free.

now we just need to  up the container:

```jsx
docker compose -f dev.docker-compose.yml up -d --build
```

to run commands in  node:

```jsx
docker compose -f dev.docker-compose.yml  exec vue-app  <comand>
```

to install dependencies:

```jsx
docker compose -f dev.docker-compose.yml  exec npm install
```

to run the project:

```jsx
docker compose -f dev.docker-compose.yml  exec npm run dev
```

to end the node container:

```bash
docker compose -f dev.docker-compose.yml down

```