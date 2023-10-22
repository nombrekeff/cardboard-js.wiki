I will get to a better guide or even a cli tool to handle this. 

you can use **[esbuild](https://esbuild.github.io/)** to bundle your app written in ts. Here's an example command:

```sh
esbuild --bundle --outfile=index.build.js --minify ./index.ts
```
* `./index.ts` in the root of your project
* `./index.build.js` is the file you will import in the **index.html**

