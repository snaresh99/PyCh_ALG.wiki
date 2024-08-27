Immutable: Not capable of, or susceptible to, change. For example, one of the immutable laws of television is that low ratings inevitably lead to cancellation.

Strings are immutable sequence objects, with each character representing an element in the sequence. As with all objects, we use methods to perform operations. Strings, being immutable, do not change the instance each method simply returns a value.

Methods Descriptions
s.count(substring, [start,end]) Counts the occurrences of a substring with
optional start and end parameters.
s.expandtabs([tabsize]) Replaces tabs with spaces.
s.find(substring, [start, end]) Returns the index of the first occurrence of a
substring or returns -1 if the substring is not
found.
s.isalnum() Returns True if all characters are
alphanumeric, returns False otherwise.
s.isalpha() Returns True if all characters are alphabetic,
returns False otherwise.
s.isdigit() Returns True if all characters are digits, returns
False otherwise.
s.join(t) Joins the strings in sequence t.
s.lower() Converts the string to all lowercase.
s.replace(old, new [maxreplace]) Replaces old substring with new substring.
s.strip([characters]) Removes whitespace or optional characters.
s.split([separator], [maxsplit]) Splits a string separated by whitespace or an
optional separator. Returns a list.
