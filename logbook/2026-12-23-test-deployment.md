# 2026-12-23 Test first deployment
Set all up for my x-mas vacation at my parent's home. Surface Pro X fckd me up once again. Had to reinstall WSL, sign up to Tailscale. Gosh, I love Tailscale! No copy bs with public ssh keys. install, sign up in Browser console and just communicate from anywhere with my local fedora machine - called her Felisha. My surface is called Mwajuma btw.
Installed Termux on my Google Pixel 9. (Oh, still need a name for her either xD)
Also signed up to Tailscale.
Forgot that my cluster was down cuz I rebooted Felisha. Almost crying at the bus why I can't check the status of my nodes with `virsh list --all`. 
After activating my k3s-network node by node I was a bit disappointed there is no default command to up the whole thang. Good idea for another new alias/function in my `.bashrc`. A for-loop is required. Never did that in bash. Good first task for the 6-7h journey (6-7 lol).

Gemini suggested to install nano on termux but I decided to start with good old `vi`. Actually not that bad on a cellphone. no distractions, no UI elements taking too much place. Wrote my first deployment.yaml to test and observe on which agent nodes the two repicla pods appear. Needed a lot of help and explanation. Also the `tab` in `vi` is like 8 whitespaces (wtf!?) - crashed. 
Found it pretty difficult like.. template specs inside deployment specs. this will take a while to remember. AI told me pros do copy and paste or use `kubectl create` to get a completely working file and then just adjust the values. But yeah I did it from scratch with tons of "why"s... 

I'm praying to get a seat with a table to put my mobile "workstation" on. `vi` on mobile phone is better than i thought, but not as good as a real keyboard for 10 finger system.

At the moment I'm writing this logbook entry with VSCodroid lying in my bed xD I'm such a were-sloth man hahaha

Tomorrow I have to make a hard decision: ArgoCD or FluxCD :thinking:
As far I know enterprises prefer ArgoCD. On the other hand dealing with FluxCD forces you to understan what's going on under the hood. AI suggests starting with ArgoCD and if understand everything there but still have questions or problems to unterstand some concepts, I can still switch to FluxCD. Then came the great idea of the former front-end developer in me: Make a educational WebUI for FluxCD: Same functionalities like ArgoCD, but you can active the "Study Mode" and everywhere you can display extra information, bubbles with hints AND of course some more standard color themes :sunglasses: ... and of course everything vibe coded with Claude cuz I want to learn GitOps/DevOps/DevSec and not React for the 100th time.
Extra plus: AI suggested to build the backend for it in GO like the one ArgoCD uses `client-go.