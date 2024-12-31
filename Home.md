Welcome to the SHA256_cracker wiki!
# SHA256_cracker
sha256_cracker is a CLI based tool build to crack hashes at lighting speed with minimal effort.


## Information to Note
From the versions 2.2.1 and above, Modes option are introduced for more versatility. This gave access to Normal(-n) and Verbose(-v) modes, Eventually modes are improved to be more versatile from version 3.3.3 where Normal mode completely replaced with Multifast(-m) which gave it ability to read hashes from a text file and crack those automatically one by one using specified wordlist. If you are using a older versions please be wary.

## Modes
- `-v`, `--verbose`
- `-m`, `--multifast`

**Note:** Multi Fast mode is significantly faster than Verbose mode. Thus, choosing Multi Fast mode is recommended. If no modes are specified, Multi Fast mode will be selected automatically.

___________________________________________________________________________________________________________________________________________________________________________
### Creator Answered Questions
**Which should I choose, Binary or Source?**
- In my opinion Choosing binary would be better because it is much easier to use and less likely to get in to an issue. **Binaries are much more faster.** Building from source is different and much more complicated, There are also prerequisite for building from source like cargo need to be installed. However if you can manage technical things in building and your confident that you can troubleshoot any issues and also if you want new updated version with new features and fixes (Note:might also have bugs too) then this should be your choice  

**Why I made this project?**
- You may say there are more tools out there in the wild which can do the same job, may also do better.Its all true. But there is freedom to any tool, which differs from each. Most of the online available tools won't give you much freedom in terms of wordlists, Online tools uses combination of wordlists into one and uses them to crack the hashes. But nothing can beat the usage of custom wordlists because generally in hacking situations may come dire often requires custom builds based on the tasks This is where our tool comes to help, which supports custom wordlists and from recent update can crack multiple hashes in wink of an eye. Another thing is I always wanted to keep the options simple and I will try my best to do the same in the future updates. There is one another reason, which may be little selfish I wanted to improve my coding knowledge in rust.

**What are ignored words?**
- While reading a wordlist and it's contents some words may contain unknown or complicated structure of words and symbols in a way where it cannot be converted to sha256 hash. Those words will be ignored and moved to next. 

**What are the versions of executable binaries, which are tagged as Pre-release?**
- Pre-release versions are generally not optimized binaries which can work fine but are slow and takes more disk space than Optimized binaries.

**What can we expect in the future?**
- Well, It is really great to push Updates. Apparently it also takes too much time and need great dedication to bring up any ideas into reality. For an instance, Initially we only had two options in our project which are to select wordlists and give input of hash. The insane thing about that is verbose was used as default mode and cannot be changed.After that we've come a long way I was thinking of getting more hash cracking options like MD5,SHA1,SHA5 etc instead of having only sha256. But the issue with this is I might have to reform the whole code from scratch because it's rust not like any other programming language everything is not that easy ;) . Also it could be skill issue from my side too, But anyways the next update will not come any time soon I'll try to code when I am free However, When it releases it'll come with more features at least I can guarantee that. 