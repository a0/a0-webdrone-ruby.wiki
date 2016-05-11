Use one of the `with_` methods with a block of code to switch to a different "context". Your block of code will be called within that context. Once done, you are back at the same place before.

You can work with the following contexts: change to a different frame of the page, change temporarly the configuration (like timeout or error handling), take action on an alert popup.

## Switching frames

Use the `with_frame` method to switch to a different frame of the page, passing the name of the frame or its number. To get back to the root frame, use the `reset` method.

```ruby
a0.ctxt.with_frame 0
a0.mark.on      …
a0.clic.on      …
a0.ctxt.with_frame 'contenido'
a0.form.mark    …
a0.form.set     …
a0.form.submit
a0.ctxt.reset
```

If you pass a block of code, webdrone will switch to that frame and take you back where you were. If your frames are nested, you can nest the `with_frame` calls.

```ruby
a0.ctxt.with_frame 0 do
  a0.mark.on    …
  a0.clic.on    …
  a0.ctxt.with_frame 'contenido' do
    a0.form.mark    …
    a0.form.set     …
    a0.form.submit
  end
end
```


## Changing parameters

Use `with_conf` to change a parameter for a block of code. For example, if you want to increase/reduce a timeout:

```ruby
a0 = Webdrone.create timeout: 5
# this part of the page is fast
…
a0.ctxt.with_conf timeout: 20 do
  # this part of the page is slow
  …
end
```

Another trick is to change the configuration of error handling.

```ruby
a0 = Webdrone.create timeout: 5
# default error handling is :raise_report
…
a0.ctxt.with_conf error: :ignore do
  # here we don't care if something fails
  …
end
```

## Working with alert popups

Just call `with_alert` method with a block of code. Webdrone **will wait** for the alert to appear, and only then will call your block of code, passing as parameter the selenium alert object. On the alert object, call `accept` to accept, `text` to get the text of the alert, and `cancel` to cancel.

```ruby
a0.ctxt.with_alert do |alert|
  if alert.text.include? 'Are you sure'
    alert.accept 
  else
    alert.cancel
  end
end
```

If you need to simply ignore an alert, use the `ignore_alert` method. FIXME: it is not supported by all browsers. FIXME: Check if you can't get back.

```ruby
a0.ctxt.ignore_alert
# no more alert popups
```


## Creating/closing tabs

Use one of the following methods:

```ruby
a0.ctxt.create_tab   # will create and switch to a new tab
a0.ctxt.close_tab    # will close the current tab
```