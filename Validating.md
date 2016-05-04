## WIP: this section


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
