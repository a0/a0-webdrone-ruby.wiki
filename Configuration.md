## WIP: this section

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
