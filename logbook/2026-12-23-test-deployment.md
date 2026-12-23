# 2026-12-23 Test first deployment
Set all up for my x-mas vacation at my parents home. surface pro x fckd me up once again. had to reinstall wsl, sign up to tailscale. Gosh, I love tailscale! No copy bs with pubclic ssh keys. install, sign up in Browser console an just communicate from anywhere with my local fedora machine - called her Felisha. My surface is called Mwajuma btw.
Installed Termux on my Google Pixel 9.
Also signed up to Tailscale.
Forgot that my cluster was down cuz I rebooted Felisha. Almost crying at the bus why I can't check the status of my nodes with `virsh status --all`. 
After activating my k3s-network node by node I was a bit disappointed there is no default command to up the whole thang. Good idea for another new alias/function in my `.bashrc`. A for-loop is required. Never did that in bash. Good first task for the 6-7h journey (6-7 lol).

Gemini suggested to install nano on termux but I decided to start with good old `vi`. Actually not that bad on a cellphone. no distractions, no UI elements taking too much place. Wrote my first deployment.yaml to test and observe on which agent nodes the two repicla pods appear. Needed a lot of help and explanation. Also the `tab` in `vi` is like 8 whitespaces (wtf!?) - crashed. 
Found it pretty difficult like.. template specs inside deployment specs. this will take a while to remember. AI told me pros do copy and paste or use `kubectl create` to get a completely working file and then just adjust the values. But yeah I did it from scratch with tons of "why"s... 

I'm praying to get a seat with a table to put my mobile "workstation" on. `vi` on mobile phone is better than i thought, but not as good as a real keyboard for 10 finger system.

At the moment I'm writing this logbook entry with VSCodroid lying in my bed xD I'm such a were sloth maaan hahaha