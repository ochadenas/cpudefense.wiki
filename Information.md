The *length* of a binary number is measured in **bi**nary digi**ts**, or simply **bits**. The numbers 0000 and 1111 both have four bits, as well as 0101 or 1110.

It turns out that this length is closely related to the concept of *information*. One bit can be interpreted as a yes/no-decision, if 1 means 'yes' and 0 means 'no'. For example, to guess a number between 1 and 8 you will need to ask questions such as "is the number greater than 4?" or "is the number even?". Each answer gives one bit of information, and you can choose your questions so that three of them are sufficient in any case.

In the same way, a letter of the alphabet can be found with five questions in the style of "does it come before 'n'?". In fact, 5 bits allow for 32 different letters, which is sufficient for many European languages. This makes the _bit_ the basic unit for information contents.

In _Chip Defense_, each time [an attacker](Attackers) is destroyed you gain information equal to its size in bits. The actual value doesn't matter: 00 and 11 both contain two bits of information, so the counter will advance by 2. When numbers become larger, the score indicator will change to **bytes** (B): 8 bits equal 1 byte. Even larger scores are shown in kibibytes (KiB), where 1 KiB = 1024 B = 8120 bits. Although it's quite impossible to have such a score, at least currently.

Hexadecimal values have 4 bits per digit, because they can have values from 0 to F (15), which is 1111 in binary.

_Note: Until 1999, the amount of 1024 B was called a _kilobyte_ (kB). For consistency with other SI units, the kilobyte's meaning was changed to 1 kB = 1000 B. To keep the former definition, the _kibibyte_ was invented, with 1 KiB = 1024 B._


