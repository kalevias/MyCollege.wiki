## User Input Validation
Data standards defined herein specify the format in which certain types of input on the website are accepted. It is recommended that, though some input formats may have strictly specified references (e.g. email), one should not manually code validation checkers that pertain to such standards, as many such validators have been written previously.

**Please keep in mind that every input must be sanitized to protect against code injection.**

Format|Reference|Constraints
--|--|--
Names||No validation required.
Password|[How should I calculate the entropy of a password?](https://crypto.stackexchange.com/a/376)|Minimum password strength required: Medium<ul><li>validate_Rentropy(password)<=40 --> Weak</li><li>validate_Rentropy(password)<=70 --> Medium</li><li>validate_Rentropy(password)>70 --> Strong</li></ul>
E-mail address|[RFC 5322](https://tools.ietf.org/html/rfc5322)|
Phone number|[Wikipedia: National conventions for writing telephone numbers](https://en.wikipedia.org/wiki/National_conventions_for_writing_telephone_numbers)|Most of the time, users will input a whole variety of telephone numbers, and since we're not using any automated calling system, we can probably perform minimal validation on the input data
Country||Only countries recognized by the United Nations may be input
State/Province||Only states or provinces within the currently selected country may be input
Street address||No validation required
Postal code||Postal codes may be up to 12 digits in length, no longer.

## Folder structure
The folder structure we're using for the site:<br>
Note: if a folder is indicated as being *ignored*, you must upload the files you include into the Google Drive, as they won't (and shouldn't) be uploaded to GitHub. This mainly applies to when we're using other people's work in code libraries, etc. If it is a library of code, just include a link to where we should get the file from for our own development servers, don't actually upload every file in that case.

* ![](http://www.contrebombarde.com/concerthall/images/24x24/folder.png).documentation
  * [what the documentation is for]
    * [the documentation]
* ![](http://www.contrebombarde.com/concerthall/images/24x24/folder.png)classes
  * ![](http://www.contrebombarde.com/concerthall/images/24x24/folder.png)entities
    * [model classes go here]
  * [controller classes go here]
* ![](http://www.contrebombarde.com/concerthall/images/24x24/folder.png)downloads
  * [temporary location where files are copied to before they can be downloaded by a user. Folder is ignored]
* ![](http://www.contrebombarde.com/concerthall/images/24x24/folder.png)files
  * [location where uploaded files are stored by the system; inaccessible to users. Folder is ignored]
* ![](http://www.contrebombarde.com/concerthall/images/24x24/folder.png)pages
  * ![](http://www.contrebombarde.com/concerthall/images/24x24/folder.png)[page name]
    * ![](http://www.contrebombarde.com/concerthall/images/24x24/folder.png)css
      * [css used **only** in *page name* go here]
    * ![](http://www.contrebombarde.com/concerthall/images/24x24/folder.png)images
      * [images used **only** in *page name* go here]
    * ![](http://www.contrebombarde.com/concerthall/images/24x24/folder.png)js
      * [JavaScript code used **only** in *page name* go here]
    * [PHP files for *page name* go here]
* ![](http://www.contrebombarde.com/concerthall/images/24x24/folder.png)resources
  * ![](http://www.contrebombarde.com/concerthall/images/24x24/folder.png)fonts
    * [fonts used across any pages go here. Folder is ignored]
  * ![](http://www.contrebombarde.com/concerthall/images/24x24/folder.png)images
    * [images used across **all** pages go here]
  * ![](http://www.contrebombarde.com/concerthall/images/24x24/folder.png)jslib
    * [JavaScript libraries used across any pages go here. Folder is ignored]
* ![](http://www.contrebombarde.com/concerthall/images/24x24/folder.png)node_modules
  * [library directory for anything we download for Node.js (if we so choose to use it). Folder is ignored]
* ![](http://www.contrebombarde.com/concerthall/images/24x24/folder.png)vendor
  * [library directory for anything we download via Composer (if we so choose to use it). Folder is ignored]

## Appendix A: Relative entropy calculation algorithm
Algorithm is written in JavaScript. Also, GitHub markdown being the garbage that it is, isn't preserving carriage returns in the code below, so you'll need to auto-format it in your IDE to see it properly organized.

`function validate_Rentropy(string) {
    var lowers = /[a-z]/;
    var uppers = /[A-Z]/;
    var digits = /\d/;
    var specials = /[^a-zA-Z0-9]/;
    var size = (lowers.test(string)?26:0)+(uppers.test(string)?26:0)+(digits.test(string)?10:0)+(specials.test(string)?32:0);
    var chars = {};
    for(var i=0; i < string.length; i++) {
        if(string.charAt(i) in chars) {
            chars[string.charAt(i)]++;
        } else {
            chars[string.charAt(i)] = 1;
        }
    }
    var h=0, p;
    for(var char in chars) {
        p = chars[char]/(size*1.0);
        h -= Math.log(p)/Math.log(2);
    }
    return h;
}`