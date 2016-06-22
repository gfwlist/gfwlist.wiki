GFWList syntax originated from [ABP filters](https://adblockplus.org/filters).

* `|`: Stands for matching from beginning (In [URI](http://www.iana.org/assignments/uri-schemes/uri-schemes.xhtml), it's **scheme**): e.g.`|http://example.com` will match:

`http://example.com`  
`http://example.com/page`  
`http://example.com.co`

It will **NOT** match (replace `www` with any subdomain):

`http://www.example.com`  
`https://example.com/page`  
`https://example.com`  
`https://www.example.com`  
`https://example.com.co`  

Same applied to `|https://example.com`.

* `||`: Stands for matching specific URI, in such a case, no need to write down scheme, e.g. `||example.com` will match (replace `www` with any subdomain):

`http://example.com`  
`http://www.example.com`  
`https://example.com`  
`https://www.example.com`  

It will **NOT** match:

`http://anotherexample.com`  
`https://anotherexample.com`  
`http://example.com.co`  
`https://example.com.co`  

_Note that ABP supports `||example.com/sample` to block ADs in both HTTP and HTTPS, but GFWList doesn't absorb this._

* `!`: Stands for comments. Line started with `!` means **NOTHING**. This is often useful for rules which need to be kept for future use, or statements for some purposes, examples:

`! Checksum: ...`
`!---------`
`!---`
`!###`
`!!`

_Note: Any characters after `!` are treated as **NOTHING** irrespective of how tricky, convoluted and far extended, they will **NOT** be parsed if in one line, but in order to keep the list sorted and regular, GFWList uses a variety of different comment styles._

* `@@`: Stands for whitelist rules. Although GFWList was designed to conform to the GFW mechanisms, it still has consideration of whitelist since sometimes there are some exceptions under special circumstances. Take a look at this:

`.example.com`
`@@|http://sub.example.com`

It means `example.com` is suffering a block while `http://sub.example.com` is not brought in.

Imagine there is a domain `example.org`, it has 8 subdomains, and 7 of them are blocked due to whatever reason, only `sub.example.org` is available. In such a case, rules can be written as:

`.example.org`
`.example.org`
`.example.org`
`.example.org`
`.example.org`


_Note that usually `|` is subsequent `@@` rules ._