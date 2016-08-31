#### 增加全局的依赖

    // the plugins we want to use 
    var plugins = [
      new webpack.ProvidePlugin({
        $: "jquery",
        jQuery: "jquery",
        "window.jQuery": "jquery"
      })
    ];
    
    // this is your webpack-config
    module.exports = {
      entry: ...,
      output: ...,
      module: ...,
      plugins: plugins
    }