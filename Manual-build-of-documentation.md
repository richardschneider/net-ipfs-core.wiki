[Issue #23](https://github.com/richardschneider/net-ipfs-core/issues/23) prevents the CI from building and deploying the documentation automatically.  For now the following steps must be manually applied

````
docfx metadata doc\docfx.json -f
docfx build doc\docfx.json -f
gh-pages -d doc\_site
````

Assuming that
````
choco install docfx
npm install gh-pages -g
````

has been performed.