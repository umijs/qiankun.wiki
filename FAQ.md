### Why dynamic imported assets missing?
You need to set your publicPath configuration to an absolute url, and in development with webpack it might be:
```js
{
  output: {
    publicPath: `//localhost:${port}`
  }
}
```

### Does qiankun compatible with ie?
Not compatible now, will be supported if enough user appeal for.