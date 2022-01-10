```
npm init -y
npm install -D @google/clasp
node_modules/.bin/clasp -v
```
https://dev.classmethod.jp/articles/vscode-clasp-setting/<br>
https://www.oit.ac.jp/rd/labs/kobayashi-lab/~yagshi/gasts.html<br>
https://tech.actindi.net/2018/09/10/083314<br>
https://qiita.com/mackeyTA/items/7fe1552b359c4c145d6b

### 1
[clasp](https://github.com/google/clasp)
```
clasp login --no-localhost
```
it makes ```.clasprc.json``` file.<br>
```--no-localhost``` for docker environment.<br>
```.clasprc.json``` should be under ```work``` directory.

### 2
tiemzone changes ```"Asia/Tokyo"``` in ```appsscript.json``` .

### 3
```
echo "{}" > package.json
```
because [this problem](https://github.com/google/clasp/issues/875) occurs.<br>
I don't know that this solution is correct.

## others
if I delete container (rebuild), account linking is deleted?<br>
> yes, because ```/root/clusprc.json``` is deleted.
