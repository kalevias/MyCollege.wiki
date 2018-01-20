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

### Appendix A: Relative entropy calculation algorithm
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