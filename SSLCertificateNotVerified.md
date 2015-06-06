Why I'm getting this error?

```bash
RestClient::SSLCertificateNotVerified: SSL_connect returned=1 errno=0 state=SSLv3 read server certificate B: certificate verify failed:
  from ../rest-client-1.8.0/lib/restclient/request.rb:445:in `rescue in transmit'
  from ../rest-client-1.8.0/lib/restclient/request.rb:350:in `transmit'
  from ../rest-client-1.8.0/lib/restclient/request.rb:176:in `execute'
  from ../rest-client-1.8.0/lib/restclient/request.rb:41:in `execute'
  from ../rest-client-1.8.0/lib/restclient.rb:65:in `get'
  from ../enceladus/lib/enceladus/requester.rb:18:in `block in get'
  from ../enceladus/lib/enceladus/requester.rb:53:in `call'
  from ../enceladus/lib/enceladus/requester.rb:53:in `perform_request'
  from ../enceladus/lib/enceladus/requester.rb:17:in `get'
```

Well, here's the thing, all the requests made to TMDb API are done using HTTP protocol over SSL, in other words, Enceladus makes requests to `https://api.themoviedb.org/3/whatever`.

In order to make that work properly, you need to ensure your OpenSSL configurations are updated and setup properly.

This is nothing to do with Enceladus neither RestClient, you'll possibly face the same issue by running:

```ruby
require 'uri'
require 'net/http'

Net::HTTP.get(URI("https://www.google.com"))
```

You might want to read the following topic to understand better what's happening and how to work it out.

- http://railsapps.github.io/openssl-certificate-verify-failed.html
- http://mislav.uniqpath.com/2013/07/ruby-openssl/

Read carefully and try to understand which scenario is associated to your issue.