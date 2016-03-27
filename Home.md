

# SmartClass - Wiki

##Install and config

####SmartClassCore
```python
git clone https://github.com/dementedshaman/smartclassCore.git
```
####SmartClassMock
```python
git clone https://github.com/dementedshaman/smartclassMock.git
```
### Install requirements
**Install virtualenvwrapper**

```python
easy_install pip
```
```python
pip install virtualenvwrapper
```

```python
mkdir ~/.virtualenvs
export WORKON_HOME=$HOME/.virtualenvs
```
Add to .bashrc and reload( source .bashrc)
```python
. /usr/local/bin/virtualenvwrapper.sh
```
```python
cd smartClassCore
mkvirtualenv Core
```
install requirements.txt
```python
pip install -r requirements
```

### Run
```python
python manage.py migrate
python manage.py runscrcipt createArdsTest
python manage.py runserver ip:port

```


* * *
#Rest API

###  ***GET***
* * *
![](http://i.imgur.com/54IqAM8.png)  
`/api/X`



```json
{"menu": {
  "id": "file",
  "value": "File",
  "popup": {
    "menuitem": [
      {"value": "New", "onclick": "CreateNewDoc()"},
      {"value": "Open", "onclick": "OpenDoc()"},
      {"value": "Close", "onclick": "CloseDoc()"}
    ]
  }
}}
```

* * *
![](http://i.imgur.com/54IqAM8.png)  
`/api/X`



```json
{"menu": {
  "id": "file",
  "value": "File",
  "popup": {
    "menuitem": [
      {"value": "New", "onclick": "CreateNewDoc()"},
      {"value": "Open", "onclick": "OpenDoc()"},
      {"value": "Close", "onclick": "CloseDoc()"}
    ]
  }
}}
```

***
![](http://i.imgur.com/54IqAM8.png)  
`/api/X`


```json
{"menu": {
  "id": "file",
  "value": "File",
  "popup": {
    "menuitem": [
      {"value": "New", "onclick": "CreateNewDoc()"},
      {"value": "Open", "onclick": "OpenDoc()"},
      {"value": "Close", "onclick": "CloseDoc()"}
    ]
  }
}}
```

### ***POST***
***
![GitHub Logo](http://i.imgur.com/6wj8foY.png) 