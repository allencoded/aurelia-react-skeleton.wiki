## Beginnings
To begin we will need to grab react so:

`npm install --save react react-dom`

We will also need the babel react preset so that we can transpile React.

`npm install --save-dev babel-preset-react`

## Webpack
You will need to make several additions / changes to your webpack config. 

Find resolve and make sure you add .jsx. It should look kinda like so:
```
resolve: {
    extensions: ['.js', '.jsx'],
    modules: [srcDir, 'node_modules'],
  },
```

Next we want to find our config line for handling .js extensions and make babel also transpile our.jsx files. Basically just change the test value to `/\.js(x?)$/i`.

```
{ 
  test: /\.js(x?)$/i,
  loader: 'babel-loader',
  exclude: /node_modules/,
},
```

Now this next part may be in your webpack config (where we just edited the test value) or in your .babelrc file. We want to add 'react' to your presets.

```
{
  test: /\.js(x?)$/,
  exclude: [/node_modules/],
  use: [
    {
      loader: 'babel-loader',
      options: {
        presets: ['env', 'react'], // this is where we add 'react'
        plugins: ['transform-decorators-legacy']
      }
    }
  ]
},
```

That is it we are done with setup.


## Calling React Components In Aurelia
My best advice for you is to follow this guide provided at [ilikekillnerds.com](https://ilikekillnerds.com/2015/03/how-to-use-react-js-in-aurelia/). Start at the "Create a custom element" section and go from there as the part before that is in JSPM.
