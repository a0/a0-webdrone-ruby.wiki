Just `require 'webdrone'` and call `Webdrone.create` with a `timeout:` parameter (required). Using the returned object you can open a URL, fill forms, click HTML elements, etc. We use `a0` as the name of this object, it is short and sweet.

For closing the browser, call `a0.quit`.

```ruby
require 'webdrone'

a0 = Webdrone.create timeout: 5
a0.open.url         'http://www.google.com/'
a0.form.set         'q', 'Servicios A0 SpA'
a0.form.submit
a0.wait.time         1
a0.clic.on          'Maps'
a0.wait.time         5
a0.quit
```

If you want to make sure the browser is closed no matter what, pass a block of code to `Webdrone.create`.

```ruby
Webdrone.create timeout: 5 do |a0|
  a0.open.url         'http://www.google.com/'
  a0.form.set         'q', 'Servicios A0 SpA'
  a0.form.submit
  a0.wait.time         1
  a0.clic.on          'Maps'
  a0.wait.time         5
end
```

Using a block on `create` has the advantage that any exception will be handled by Webdrone. See [[Error Handling]].


## Changing Browsers

By default, Webdrone uses Firefox. To change the browser, use the `browser:` parameter:

```ruby
a0 = Webdrone.create timeout: 10, browser: :chrome
```

Current tested browsers are `:firefox`, `:safari`, `:ie` and `:chrome`; running on OS X, Linux and Windows.







Working with forms:

```ruby

Webdrone.create do |a0|
  a0.open.url       'http://www.google.com/'
  a0.form.set         'q', 'A0::WebDrone'
  a0.form.submit
end


# or
a0.form.with_xpath '//label[contains(.,"%s")]/following-sibling::*/*[self::input | self::textarea | self::select]' do
  set               'label', 'value'
  xlsx              sheet: 'ejemplo'
end
a0.form.submit
```

Filling a form from an xlsx spreadsheet:
```ruby
TODO
```



Config:

```ruby
puts Dir.pwd + '/' + a0.conf.outdir + '/'
a0.conf.conf.error = :raise_report
puts a0.conf.conf.error
a0.conf.conf.error = :ignore
puts a0.conf.conf.error
```

Saving screenshots and downloaded files to a directory:

```ruby
a0 = Webdrone.create create_outdir: true
print a0.conf.outdir            # <= default is webdrone_output_%date%_%time%

a0.open.url     'http://www.google.cl/'
a0.form.set     'q', "Download sample file filetype:xls\n"
a0.shot.screen  'homepage'      # screenshot is saved in output directory
a0.clic.xpath   '//h3'          # xls file is saved in output directory

# or specify directory yourself
a0 = Webdrone.create outdir: '/tmp/evidences'
print a0.conf.outdir            # <= "/tmp/evidences"
```



Creating tabs and switching iframes:

```ruby
a0.ctxt.create_tab
a0.open.url     'http:://example.com/'
a0.ctxt.with_frame 'iframe_name' do 
  a0.find.on  'Some link or button'
end
```

Getting text:

```ruby
puts  a0.text.id        'some_id'
puts  a0.text.xpath     'some_xpath'
```

Verifying text and HTML attributes

```ruby
a0.vrfy.id    'some_id', contains: 'SOME TEXT'
a0.vrfy.xpath 'some_xpath', eq: 'EXACT TEXT'
a0.vrfy.link  'link', attr: 'disabled', eq: 'true'
a0.vrfy.link  'link', attr: 'sample', contains: 'something'
```

Running Javascript commands

```ruby
a0.exec.script 'return location.href'
a0.exec.script 'return document.documentElement.innerHTML'
```