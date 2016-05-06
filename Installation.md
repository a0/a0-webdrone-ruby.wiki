## Windows

1. Download and install Ruby 2.1.8 and from http://rubyinstaller.org/downloads/
2. Download and extract DevKit for 2.0 and above from http://rubyinstaller.org/downloads/
3. Start Command Prompt with Ruby, change destination to DevKit dir and then run:
    ```ruby dk.rb init``` and ````ruby dk.rb install``` 
4. Install Webdrone ```gem install webdrone```
5. Test installation, start Interactive Ruby ```irb```

```ruby
require 'webdrone'
a0 = Webdrone.create browser: :firefox, timeout: 5
a0.open.url         'http://www.google.com/'
a0.quit
``` 
### Optional
1. Download ChromeDriver from https://sites.google.com/a/chromium.org/chromedriver/
2. Extract ```chromedriver.exe``` and copy on ...Ruby21\bin or some destination in PATH
3. Test ChromeDriver

```ruby
require 'webdrone'
a0 = Webdrone.create browser: :chrome, timeout: 5
a0.open.url         'http://www.google.com/'
a0.quit
``` 

## Mac OSX

## Linux
### Ubuntu 16.04
1. Install Dependency and Webdrone
```
$ sudo apt-get install ruby-full rubygems-integration
$ sudo apt-get install zlib1g-dev
$ sudo gem install webdrone
```
2. Test installation, start Interactive Ruby ```irb```

```ruby
require 'webdrone'
a0 = Webdrone.create browser: :firefox, timeout: 5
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
