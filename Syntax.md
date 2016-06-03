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