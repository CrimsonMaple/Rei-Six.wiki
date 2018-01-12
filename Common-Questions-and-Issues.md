**Question:** I'm on a firmware lower than 11.4 and Rei-Six won't boot! HALP PLZ.

**Technical Answer:** Currently, Rei-Six runs by using Native_Firm binaries xored by the memekey.
Essentially, this means it doesn't use the same firmware as the one you are on. This leads to issues on 3dses (plural?) with lower firmwares, and is not very future proof for later versions, encase say, Nintendo decides to update the Native_Firm to patch some exploit. You can fix this by using the commits feature and going back in the commit history to where you can find a firmware.bin for your firmware exists. If you can't find one, use the commits for the original ReiNand. Alternatively, use Luma to update to 11.6 and then load up Rei-Six.

**Answer for the rest of us:** You need to go look for an older firmware.bin in the commit history. Annoying, yeah. Sorry, I hate it too. I want to fix that. Alternatively, use Luma to update to 11.6 and then load up Rei-Six.
***
**Question:** Is Rei-Six any better than Luma?

**Answer:** Depends on your definition of better. To put it simply, Rei-Six is a stripped down Luma, with what I see as necessary features of a minimalist CFW. If you were expecting a list of reasons to switch, you will be sorely disappointed. But if you don't like Luma, and you want a different CFW on b9s, this is probably the easiest to switch to.
***
**Question:** There is no chainloader! HALP.

**Answer:** There isn't one, and there will never be one on Rei-Six. I see it as a bloat feature, that can really just be left to the bootloader. Use something like GM9 as your bootloader if you need a chainloader. I'm not adding one to Rei-Six.
***
**Question:** Why are you making this? It's a lame and stupid project.

**Answer:** I disliked Luma, I don't know why, I just never liked the project. I guess the project never quite filled my wants. I also wanted to create something to call my own, I guess that's why. I respect the authors, and use tons of their code because I'm not talented enough yet to write these patches on my own. So, I made Rei-Six as a joke with my friend.
