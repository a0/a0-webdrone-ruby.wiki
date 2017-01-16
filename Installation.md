To use Webdrone in your computer, the following steps are required:

1. Install Ruby 2.x or newer
2. Install Webdrone gem
3. Install browser drivers from selenium (optional).

How to do those steps is described for your OS below. Once you are done, go and read [[Basic Usage]].

## Windows

1. Download and install Ruby 2.2.6 and from http://rubyinstaller.org/downloads/
2. Download and extract DevKit for 2.0 and above from http://rubyinstaller.org/downloads/
3. Start Command Prompt with Ruby, change destination to DevKit dir and then run:
    ```ruby dk.rb init``` and ````ruby dk.rb install``` 
4. Install Webdrone ```gem install webdrone```
5. Install (Firefox 46) https://ftp.mozilla.org/pub/firefox/releases/46.0/win32/en-US/
6. For (selenium-webdriver > 2.53.4) download Geckodriver from https://github.com/mozilla/geckodriver/releases
7. Extract ```geckodriver.exe``` and copy on ...Ruby22\bin or some destination in PATH 

### Unresolved problem with (Firefox 47+)

1. Selenium WebDriver may cause Firefox to crash https://www.mozilla.org/en-US/firefox/47.0/releasenotes/
2. For (Firefox 47+) download Geckodriver from https://github.com/mozilla/geckodriver/releases
3. Extract ```geckodriver.exe``` and copy on ...Ruby22\bin or some destination in PATH 
4. This change breaks compatibility with webdrone, the problem will be fixed in the future

## Test installation
Start Interactive Ruby ```irb```

```ruby
require 'webdrone'
a0 = Webdrone.create timeout: 5
a0.open.url         'http://www.google.com/'
a0.quit
``` 
### Optional
1. Download ChromeDriver from https://sites.google.com/a/chromium.org/chromedriver/
2. Extract ```chromedriver.exe``` and copy on ...Ruby22\bin or some destination in PATH
3. Test ChromeDriver

```ruby
require 'webdrone'
a0 = Webdrone.create browser: :chrome, timeout: 5
a0.open.url         'http://www.google.com/'
a0.quit
``` 

## Mac OSX

I suggest to use RVM, so you don't mess up your system ruby installation.

### RVM

1. Install Homebrew from http://brew.sh if you haven't.

2. Follow the instructions from http://rvm.io to install RVM & Ruby, but it should be:
```bash
$ gpg --keyserver hkp://keys.gnupg.net --recv-keys 409B6B1796C275462A1703113804BB82D39DC0E3
$ \curl -sSL https://get.rvm.io | bash -s stable --ruby
```

3. Restart your Terminal app and install the webdrone gem:
```bash
$ gem install webdrone
```

4. Test installation, start Interactive Ruby ```irb```

```ruby
require 'webdrone'
a0 = Webdrone.create timeout: 5
a0.open.url         'http://www.google.com/'
a0.quit
``` 

## Linux
### Ubuntu 16.04

1. Install Dependency and Webdrone
```
$ sudo apt-get install ruby-full rubygems-integration
$ sudo apt-get install zlib1g-dev
$ sudo gem install webdrone selenium-webdriver:2.53.4
```
### Unresolved problem with (Firefox 47+)
Install (Firefox 45)
```
## Check version avalaible
$ apt-cache madison firefox
## Install specific version
$ sudo apt-get install firefox=45.0.2\*
## Hold version upgrade
$ sudo apt-mark hold firefox
## Check version hold
$ dpkg --get-selections | grep "firefox"
```

2. Test installation, start Interactive Ruby ```irb```

```ruby
require 'webdrone'
a0 = Webdrone.create timeout: 5
a0.open.url         'http://www.google.com/'
a0.quit
``` 

## Raspberry Pi
### Raspberry Pi 3
1. Install Dependency and Webdrone
```
$ sudo apt-get install ruby-full
$ sudo apt-get install rubygems
$ sudo apt-get install iceweasel
$ sudo gem2.1 install webdrone
```
2. Test installation, start Interactive Ruby ```irb```

```ruby
require 'webdrone'
a0 = Webdrone.create browser: :firefox, timeout: 5
a0.open.url         'http://www.google.com/'
a0.quit
``` 
