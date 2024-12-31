## Trivial Issues
1. From the recent update, in Multi-Fast mode when cracking hashes the output follows general numbering system in order for hashes count.As it works well at completion it shows total hashes got succeeded in cracking. This creates a problem where as it follows same numbering order for the whole program. The issue can be like this

   1.Hash x is cracked

   2.Hash y cannot be cracked

-> 2.Hash z is cracked

[+] Total hash cracked 2

## Flaws (Takeaways)
2. To be honest there are better tools for this anyway as I said in [Creator Answered Questions](https://github.com/apocalypsecracker/SHA256_cracker/wiki#creator-answered-questions) I made this tool to be fast and at same time I can improve my Rust programming knowledge. This flaw need to be fixed but I think if I do that the speed of the program may reduced. The reason I am saying this is the flaw is in file_pass function particularly in the BuffReader which is used to read the contents of wordlists and hash file if provided. While reading the contents of a file it may ignore words with symbols like !,␦,_ etc. Apparently this makes easier to convert them to bytes and vice versa or from UTF8 encoding. As a result of this issue hashes with plaintext which had symbols in them cannot be cracked as it cannot be read from wordlists. This issue can be universal as you can see many online tools cannot crack hashes with original plaintext contains symbols. If you presume the hashes you meant to crack may contain symbols in their plaintext like this 
   - ␦xCvBnM,
   - a6_123
   - *7¡Vamos!

you may wait for a fix or use the wordlists anyway