# bin
## gollum
[code](https://github.com/tttaaaa/gollum/blob/master/bin/gollum)

This is executable file. Main work is argument Handling and calling server.

### Change Program Path(line3)
What is this?
> $:.unshift File.join(File.dirname(__FILE__), *%w[.. lib])

$: is array of execution path for Ruby.

this is in my enviroments.
```ruby
irb(main):001:0> $:
=> ["/Library/Ruby/Site/2.0.0", "/Library/Ruby/Site/2.0.0/x86_64-darwin15", "/Library/Ruby/Site/2.0.0/universal-darwin15", "/Library/Ruby/Site", "/System/Library/Frameworks/Ruby.framework/Versions/2.0/usr/lib/ruby/vendor_ruby/2.0.0", "/System/Library/Frameworks/Ruby.framework/Versions/2.0/usr/lib/ruby/vendor_ruby/2.0.0/x86_64-darwin15", "/System/Library/Frameworks/Ruby.framework/Versions/2.0/usr/lib/ruby/vendor_ruby/2.0.0/universal-darwin15", "/System/Library/Frameworks/Ruby.framework/Versions/2.0/usr/lib/ruby/vendor_ruby", "/System/Library/Frameworks/Ruby.framework/Versions/2.0/usr/lib/ruby/2.0.0", "/System/Library/Frameworks/Ruby.framework/Versions/2.0/usr/lib/ruby/2.0.0/x86_64-darwin15", "/System/Library/Frameworks/Ruby.framework/Versions/2.0/usr/lib/ruby/2.0.0/universal-darwin15"]
```

* unshift is method that add each auguments to top of array.
* *(Aster) support Variable-length argument.
* 'File.dirname(__FILE__)' return relative path that directory of this file.
* File.join return '../lib' 

What is purpose?
require lib/gollum.rb

### definition(line10-19)
define default value that web server listen for and default wiki-option.

### option paraser(line21-177)

### get gollum path(line180)

### execution app
#### use irb(line182-240)

#### start gollum app(line241-293)