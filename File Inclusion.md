
**Template Engines** - when the header and footer has to be the same for all webpages in a website, we can use it as a template and insert dynamic content in it , using `index.php/?params`

`[ HARDCODED HEADER CODE ]`
     
     `--> DYNAMIC CONTENT GOES HERE <--`

`[ HARDCODED FOOTER CODE ]`

When the params can be anything:
.e.g.http://website.com/index.php?page=../../../../etc/passwd
This is **LFI**

**PHP**:
`$_GET['language']`
`include()`

**NodeJS**:
`fs.readFile()` (Direct File Reading)
`res.render()` (Path-Based Parameters)

`include` and `require` are highly dangerous because they execute code. `file_get_contents` only reads text, but it can fetch text from external websites (Remote URLs).