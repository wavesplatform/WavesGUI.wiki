# Setting up dev environment
## Linux-like systems
Suppose we are working in Ubuntu (in other systems that should be similar):

```
sudo apt-get install nodejs npm git
```

## Windows
For Windows things are different (that's why you probably love it), you have to install tools manually:
* [node.js](https://nodejs.org/en/download/)
* [git](https://git-scm.com/downloads)

# Running Waves Client from sources

```
git clone https://github.com/wavesplatform/WavesGUI.git
cd WavesGUI
npm i
npm run server
```

# Network configuration

## Client distribution for your private blockchain
You need to know how the blockchain parameters work. You can change them in the _ts-scripts/meta.json_ file.