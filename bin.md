# bin
## gollum
[code](https://github.com/tttaaaa/gollum/blob/master/bin/gollum)

This is executable file. Main work is argument Handling and calling server.

### ???(line3)
What is this?
> $:.unshift File.join(File.dirname(__FILE__), *%w[.. lib])

$ is Global Varialble, and $: is...?

```ruby
irb(main):001:0> $:
=> ["/Library/Ruby/Site/2.0.0", "/Library/Ruby/Site/2.0.0/x86_64-darwin15", "/Library/Ruby/Site/2.0.0/universal-darwin15", "/Library/Ruby/Site", "/System/Library/Frameworks/Ruby.framework/Versions/2.0/usr/lib/ruby/vendor_ruby/2.0.0", "/System/Library/Frameworks/Ruby.framework/Versions/2.0/usr/lib/ruby/vendor_ruby/2.0.0/x86_64-darwin15", "/System/Library/Frameworks/Ruby.framework/Versions/2.0/usr/lib/ruby/vendor_ruby/2.0.0/universal-darwin15", "/System/Library/Frameworks/Ruby.framework/Versions/2.0/usr/lib/ruby/vendor_ruby", "/System/Library/Frameworks/Ruby.framework/Versions/2.0/usr/lib/ruby/2.0.0", "/System/Library/Frameworks/Ruby.framework/Versions/2.0/usr/lib/ruby/2.0.0/x86_64-darwin15", "/System/Library/Frameworks/Ruby.framework/Versions/2.0/usr/lib/ruby/2.0.0/universal-darwin15"]
```

* unshift is method that add each auguments to top of array.
* *(Aster) support Variable-length argument.

### definition(line10-19)
define default value that web server listen for and default wiki-option.