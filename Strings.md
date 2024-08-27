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


![image](https://github.com/user-attachments/assets/19892a0c-0022-4dc1-a686-40fad29210ee)

![image](https://github.com/user-attachments/assets/197a8ad5-8ade-4ac5-b913-f9e062d1cd24)

Another common operation is traversing through a string with a loop, for example:

for i in enumerate(greet[0:5]): print(i)
(0:'h')
(1:'e')
(2:'l')

![image](https://github.com/user-attachments/assets/a00d9009-bb59-4866-8136-3a2e725bf722)

![image](https://github.com/user-attachments/assets/3c93e30d-239e-4d72-97a6-7568fd8dbdae)

![image](https://github.com/user-attachments/assets/df91830f-610f-469a-8c76-f7182f51f4ca)






