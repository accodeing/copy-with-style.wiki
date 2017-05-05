## Copy to Google docs (ruby)
Google docs don't like RTF, but does like HTML. Just copying the HTML code isn't enough though, it will just get pasted as text. The clipboard needs to set the right type on the clip. I use this small script and pipe the HTML output from the package there to get it into the clipboard with the proper HTML encoding:

```ruby
#!/usr/bin/env ruby
# encoding: UTF-8

require 'pasteboard'

Pasteboard.new.put [[ Pasteboard::Type::HTML, ARGF.read ]]
```
 * Make sure you have ruby installed (one version ships with OS X, so you should be good), `ruby -v`.
 * Copy the script into a file in `/usr/local/bin/` (or any other location that is in your path).
 * Make the script executable, `chmod +x /path/to/script`.
 * Install the gem, `gem install pasteboard`.

And you are good to go.