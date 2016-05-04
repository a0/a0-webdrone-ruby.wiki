## WIP: this section

Creating tabs and switching iframes:

```ruby
a0.ctxt.create_tab
a0.open.url     'http:://example.com/'
a0.ctxt.with_frame 'iframe_name' do 
  a0.find.on  'Some link or button'
end
```

Changing parameters
```ruby
a0 = Webdrone.create timeout: 20
a0.open.url          'http://webdrone.io'
a0.ctxt.with_config timeout: 1, error: :ignore do
  a0.clic.on         'Nonexistent'
end
```end