If you want to contribute to cardboard, you will first need to set up the project. It's very easy though.


### Clone repo (or your fork)
```
git clone git@github.com:nombrekeff/cardboard-js.git
```
> You will usually clone your forked repository.


### Install dependencies
After cloning navigate into the project: `cd cardboard-js`
And then install npm dependencies:
```
npm install
```

### Building project

* For building the project:
```
npm run build
npm run build:watch
```

* For building the examples ([`examples`](https://github.com/nombrekeff/cardboard-js/tree/main/examples) folder):
```
npm run build:example
npm run build:example:watch
```

### Running examples

You can do this in any way you want, you just need to launch a server that will host the example pages. I use an extension in VSCode called Liveserver. There are plenty of options:
* [live-server](https://www.npmjs.com/package/live-server)
* [VSCode Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer)

### Testing project
```
npm run test
npm run test -- --watchAll
```






