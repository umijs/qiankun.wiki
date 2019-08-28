### Why dynamic imported assets missing?
You need to set your publicPath configuration to an absolute url, and in development with webpack it might be:
```js
{
  output: {
    publicPath: `//localhost:${port}`
  }
}
```

### How to guarantee the main app stylesheet isolated with sub apps?
Qiankun will isolate stylesheet between your sub apps automatically, you can manually ensure isolation between master and child applications. Such as add a prefix to all classes in the master application, and if you are using [ant-design](https://ant.design), you can follow [this doc](https://ant.design/docs/react/customize-theme) to make it works.

### How to make sub app to run independently?
The approach is provide a environment flag:
1. Build out two bundler with the different environment variable:
```js
if (!process.env.QIANKUN_MASTER) {
  render();
}

export const mount = async () => render();
```
2. Master provide a runtime global variable to mark the environment:

```js
if (!window.inQiankunMaster) {
  render();
}

export const mount = async () => render();
```

### Could I active two sub apps at the same time?
How many sub apps are active are depends on you, for example:
```js
registerMicroApps(
  [
    // define the activeRule by your self
    { name: 'react app', entry: '//localhost:7100', render, activeRule: () => window.isReactApp },
    { name: 'react15 app', entry: '//localhost:7102', render, activeRule: () => window.isReactApp },
    { name: 'vue app', entry: '//localhost:7101', render, activeRule: () => window.isVueApp },
  ],
)
```
`react app` and `react15 app` will show in viewport at the same time while activeRule returns truty.
Notice that no more than one application that relies on router can be displayed on the page at the same time, as the browser has only one url location, if there is more than one routing apps, it will definitely result in one with 404.

### How to extract the common library？
> Don’t share a runtime, even if all teams use the same framework.  - [Micro Frontends](https://micro-frontends.org/)

Although sharing dependencies isn't a good idea, but if you really need it, you can external the common dependencies from sub apps and then import them in master app.

In the future qiankun will provide a smarter way to make it automatically.

### Does qiankun compatible with ie?
Not compatible now, will be supported if enough user appeal for.