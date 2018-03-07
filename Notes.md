Notes
3-1-2018

## Questions
- [ ] I have a sensor, how do I share it?
- [ ] What info is there?
- [ ] How do I get the info?

## Answers
- [x] I have a sensor, how do I share it?
You can query the database either through a js api (room-client), or directly through the available protocols in room-server. Here we'll work through how to use room-client. If you want to share a visualizer/sensor, to get started you can add your code to the examples folder in room-client (see particles).
- [ ] What info is there?
- [ ] How do I get the info?

### Steps
Install the codebase:

```
git clone https://github.com/jedahan/research.git
git submodule update --init --recursive
cd room-client
git pull origin master
```

then do

`yarn examples`

navigate to `http://localhost:5000` in your browser. You are seeing the index.html file in the room-client/examples folder. To see other examples, do e.g. `http://localhost:5000/particles`. 

If you look in the index.html file, it is expecting that you are running the room-server locally (this is the relevant line in index.html: `<script src="http://localhost:3000/socket.io/socket.io.js" ></script>`). If you want to point to the room-server running on the crosby machine, change this to `<script src="http://crosby.cluster.recurse.com:3000/socket.io/socket.io.js" ></script>`.

If you want to run room-server locally, do

```
cd ~/research/room-server
yarn install
node server
```


