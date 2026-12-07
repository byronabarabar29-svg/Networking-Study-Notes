#Networking 04-12-2026

--- 

the latest version of the [[IP]], designed to solve [[IPV4]] address exhaustion by using 128-bit addresses instead of 32-bit addresses. It provides roughly 340 undecillion (3.4 × 10³⁸) unique addresses, written as eight groups of four hexadecimal digits separated by colons.

- tunneling - the technique in which you encapsulate ipv6 address in an [[IPV4]] address
- dual stack - allows [[IPV4]] and ipv6 to coexist with each other

- Represented by hexadecimal numbers (hextets)
**0 1 2 3 4 5 6 7 8 9 A B C D E F**

are 128 bits in length and written as a string of hexadecimal values. Every four bits is represented by a single hexadecimal digit; for a total of 32 hexadecimal values, as shown in the figure. IPv6 addresses are not case-sensitive and can be written in either lowercase or uppercase.

ipv6 preferred format examples:
2001 : 0db8 : 0000 : 1111 : 0000 : 0000 : 0000: 0200
2001 : 0db8 : 0000 : 00a3 : abcd : 0000 : 0000: 1234
2001 : 0db8 : 000a : 0001 : c012 : 9aff : fe9a: 19ac

#### Rules in formatting IPv6
- Omit leading 0's
- Any string consisting of only zeroes can be omitted with a double colon (::) ex:
|-- 2001 : 0db8 : 0000 : 00a3 : abcd : 0000 : 0000: 1234--|
|-- 2001 : 0db8 : 0000 : 00a3 : abcd :: 1234--|

![[Pasted image 20261205090503.png]]


### PROTOCOLS
1.) [[ICMPv6]]