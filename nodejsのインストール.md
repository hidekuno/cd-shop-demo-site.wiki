nodejsの導入手順( Ubuntu 20.04.6 LTS)
```
sudo apt install nodejs npm -y
sudo npm install n -g
sudo n stable
sudo npm update npm -g
sudo apt purge nodejs nodejs-* npm -y
sudo npm install -g create-react-app
sudo npm install -g fs-extra
create-react-app cd-shop-demo-site
sudo n 16.20.0
```

nodejsの導入手順( MacOS )
```
sudo npm install n -g
sudo n stable
sudo npm update npm -g
brew uninstall node
sudo rm -rf /usr/local/Cellar/node/20.4.0
sudo n list
sudo n 16.20.0
```

eslintの導入手順
```
npm install --save-dev eslint@latest
npm install --save-dev eslint-plugin-react
npm install --save-dev eslint-plugin-jsx-a11y
npm install --save-dev eslint-plugin-import
```

nodeのバージョン切り替え
```
n ls-remote --all|grep ^14
sudo n install 14.21.3
sudo n 14.21.3
```