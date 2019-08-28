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

### Does qiankun compatible with ie?
Not compatible now, will be supported if enough user appeal for.