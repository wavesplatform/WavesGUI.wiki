Suppose we are working in ubuntu (in other systems should be similar)

```
sudo apt-get install nodejs npm git
mkdir cbk
cd cbk
git clone git@github.com:wavesplatform/WavesGUI.git ./

npm install
```

Change the settings of any network (for example node address for testnet) in a file [Gruntfile.js](https://github.com/wavesplatform/WavesGUI/blob/master/Gruntfile.js#L90)

Then build a distribution with

`grunt distr`

the compiled distribution will be in the folder `./distr/testnet`. You can open `./distr/testnet/index.html` in your browser and enjoy!