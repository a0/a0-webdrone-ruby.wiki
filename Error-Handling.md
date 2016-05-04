You can configure what does Webdrone when an error occurs, passing the `error:` parameter with the following values:

1. `:raise_report` will report the error and raise a Webdrone Exception (default).
2. `:raise` will raise a Webdrone Exception.
3. `:ignore` will ignore any error.

```ruby
a0 = Webdrone.create timeout: 5, error: :ignore
a0.open.url          'http://webdrone.io'
a0.clic.on           'Nonexistent'         # will timeout in 5 seconds, and ignore the item was not found
a0.clic.on           'Features'
```

If you want to ignore just some parts of your scripts, use this [[Context]] trick:
```ruby
a0 = Webdrone.create timeout: 5
a0.open.url          'http://webdrone.io'
a0.ctxt.with_conf error: :ignore do
  a0.clic.on         'Nonexistent'
end
a0.clic.on           'Features'
```

## Console

When developing your scripts, it will be useful to use a console where you can try Webdrone and other ruby commands. Just put `Webdrone.irb_console` anywhere on your script.

```ruby
a0 = Webdrone.create timeout: 5, error: ignore
a0.open.url          'http://webdrone.io'
a0.clic.on           'Features'

Webdrone.irb_console
```

## Developer Mode

Another options is to put a console whenever an error occurs. For this, set to `true` the `developer:` parameter.

```ruby
a0 = Webdrone.create timeout: 5, developer: true
a0.open.url          'http://webdrone.io'
a0.clic.on           'Nonexistent'         # will timeout in 5 seconds, report the error (because the default es error: :raise_report) and ask you for a console
a0.clic.on           'Features'
```

You can choose the stack where you want to use the console (and see those stack variables). An example of the developer mode is:
```ruby
$ ruby test.rb
================================ EXCEPTION DUMP ================================
Selenium::WebDriver::Error::TimeOutError: timed out after 1 seconds
00:     from /Users/amartoq/.rvm/gems/ruby-2.2.1@webdrone/gems/selenium-webdriver-2.53.0/lib/selenium/webdriver/common/wait.rb:76:in `until'
01:     from /Users/amartoq/.rvm/gems/ruby-2.2.1@webdrone/gems/webdrone-1.0.0/lib/webdrone/wait.rb:22:in `for'
02:     from /Users/amartoq/.rvm/gems/ruby-2.2.1@webdrone/gems/webdrone-1.0.0/lib/webdrone/find.rb:58:in `xpath'
03:     from /Users/amartoq/.rvm/gems/ruby-2.2.1@webdrone/gems/webdrone-1.0.0/lib/webdrone/find.rb:46:in `on'
04:     from /Users/amartoq/.rvm/gems/ruby-2.2.1@webdrone/gems/webdrone-1.0.0/lib/webdrone/clic.rb:16:in `clic'
05: ==> from test.rb:4:in `<main>'
========================== 2016-05-04 15:26:22 -0300  ==========================
============================== DEVELOPER CONSOLE  ==============================
Enter stack index [5] or 'exit': 
```

Don't use `developer: true` in production scripts or they will hang.