可以拿到瀏覽器的資訊，可以用這個來判斷是不是手機
```ruby
request.user_agent =~ /Mobile|webOS|Android/
#=> "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_12_3) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/56.0.2924.87 Safari/537.36"
```
[此網站可以辨識瀏覽器的資訊](http://detectmobilebrowsers.com/)

https://ernie.io/2011/01/05/mobile-devices-and-rails-maintaining-your-sanity/
http://railscasts.com/episodes/199-mobile-devices
http://scottwb.com/blog/2012/02/23/a-better-way-to-add-mobile-pages-to-a-rails-site/