note: current install and setup is aimed towards contributors. The wiki will provide high level instructions for end users.

### Debian 
#### Install

```git clone https://github.com/teamTALIMA/BeastieBot```

```sudo apt-get install nodejs```

```sudo apt-get install npm```

```cd BeastieBot```

```npm install```

#### Setup
```cp config/secrets-example.js config/secrets.js```

```nano config/secrets.js```

#### Run
```nodejs index.js```

#### Troubleshooting
> SyntaxError: Block-scoped declarations 

Nodejs is out of date

```sudo npm cache clean -f```

```sudo npm install -g n```

```sudo n stable```

```sudo rm -f /usr/bin/nodejs```

```sudo ln -s /usr/local/n/versions/node/7.10.0/bin/node /usr/bin/nodejs```

Check version:

```nodejs -v```

```v7.10.0```

### Windows 

#### Install
Download and install Node.js

``` https://nodejs.org/en/ ```

Open command prompt and change to your development folder

```git clone https://github.com/teamTALIMA/BeastieBot ```

```cd BeastieBot ```

```npm install```

#### Setup
```copy config\secrets-example.js config\secrets.js```

```notepad config\secrets.js```

#### Run
```node index.js```
