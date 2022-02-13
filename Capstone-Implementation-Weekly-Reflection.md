### Week 1 (1/17-1/23)

Me and the team met with Devin this week and received each of our assignments for Sprint 1. For me, I was assigned to research and configure a target that is vulnerable to a Buffer Overflow exploit. Did a bit of [research](https://github.com/richnadeau/Capstone/wiki/Common-Vulnerabilities-and-Exposures-(CVEs)#cve-2019-12518---anviz-crosschex---buffer-overflow-metasploit) on this on Sunday and am planning to try and configure it during week 2. 

I have not encountered any issues this week as it was just a regroup and research week for me. Getting a good start on this Tuesday and Wednesday in week 2 will definitely be a good idea as I do not want to fall behind.

### Week 2 (1/24-1/30) 

On **Tuesday **I started to sysprep my Windows Desktop needed for the vulnerability to be installed on (it can be installed on either a server or desktop but I decided to use just a desktop for now). Will begin trying to configure the box tomorrow.

On **Wednesday**, I finished sysprepping the Windows 10 machine and started trying to configure the Anviz CrossChex application. The application was being difficult as it needed to be set up with a legitimate email (probably for verification purposes). I switched over to another exploit (Free MP3 CD Ripper 2.8) and did [research](https://github.com/richnadeau/Capstone/wiki/Common-Vulnerabilities-and-Exposures-(CVEs)#free-mp3-cd-ripper-28) as well as successfully installed and configured the application onto Windows 10. Will need to test the exploit for this Windows 10 box still just to confirm that it works.

On **Friday**, I started looking into FreeFloat FTP Server 1.0 as a Buffer Overflow vulnerable app option as the CD Ripper one is only local. I had some issues getting it to work as it made my VM extremely slow (Windows 10 Pro 21H1). It was eventually able to get installed and running on there though, but it would not be practical to use this version of Windows for the vulnerable app.

On **Sunday**, I installed and configured FreeFloat FTP Server 1.0 onto Windows 10 LTSC the same way I did with Windows 10 Pro 21H1. This version of Windows 10 I used today had no issues with running the vulnerable software so I was able to go onward with trying to exploit it. I tried to used [this python script](https://www.exploit-db.com/raw/46763) (including running the MSFVenom command to generate shellcode and using the Metasploit module to setup/start the listener) and had no luck doing so. The result of the script for me would just close or crash the FTP server that was running on the vulnerable machine. On the bright side, that means the vulnerable server is working and I am able to remotely close/crash it using this script, but unfortunately I have yet to crack how to open up a remote session with the listener that is open.

### Week 3 (1/31-2/06)

On **Tuesday**, I resumed my efforts into trying to figure out how to do Buffer Overflow via multiple different scripts listed online (exploit-db) with no luck. Played around with Immunity Debugger to see what was going on with the program but was immediately overwhelmed with the amount of values spat at me that I was uncertain about. Watched a few YouTube videos to try and help decipher how Buffer Overflow and Immunity Debugger works still being left a bit confused. Scheduled a meeting with Devin tomorrow during his office hours and a meeting with Mohammed to try and get some much needed guidance for this exploit. Luckily, the program is still crashing after each script I have been running which I think is a good sign.

On **Wednesday**, I briefly met with Devin during his office hours and he guided me towards a helpful YouTube video and good documentation to try and get myself on the right track. I later met with Mohammed for a few hours and we both went through the YouTube video and documentation Devin provided me together. I made a lot of progress with my understanding of Buffer Overflow, but unfortunately we could not get any exploit to work still as the program was still just crashing. We were able to change the EIP though, so that was a plus. I will update Devin with my progress tomorrow during our meeting.

On **Thursday**, the team met with Devin and was told that my project was going to be more of a long-term project due to the complexity of it. I was tasked with starting to look at redeployment of our older exploits from last semester while I still work on the Buffer Overflow exploit as well.

**Friday** was a big breakthrough day for me as I finally got the exploit working. I was able to open calc.exe remotely and then eventually open a reverse shell into the target machine as well using the exploit. Tomorrow I will document the steps I took to get there. Re watching the YouTube video Devin sent me definitely helped.

On **Saturday**, I updated my [documentation](https://github.com/richnadeau/Capstone/wiki/FreeFloat-FTP-1.0) and uploaded all my most current working scripts to my GitHub. Relieved to be able to finish the week strong and finally crack the Buffer Overflow exploit. Next week I will mostly be focusing on getting some rust off of my Ansible skills and automating the FreeFloat vulnerability and getting into the redeployment of other boxes from last semester as well. I will also need to do come up with a storyboard for the FreeFloat vulnerable server as well.

### Week 4 (2/07-2/13)

On **Tuesday**, I unfortunately realized that the exploit can be a bit trickier than anticipated as the JMP ESP part of my Exploit script changes on reboot. This means the only way a student would be able to exploit this would be if they used immunity debugger on the machine there are trying to exploit to figure out the JMP ESP on the current session. This definitely put a foil in my plans as I thought I would be able to just put the executable in the "Start Up" Directory for the local admin account and then the student could exploit it on boot up. Tried looking into ways on how to fix this issue with no luck coming up yet.

On **Wednesday**, despite the unfortunate results of yesterday I began working on the storyboard of the box as well as the Ansible deployment of the box. Decided to name the box WHITETREE in reference to the white tree of Gondor. The Ansible Playbook I pushed today is working but it still needs some things added as the exploit is still unexploitable without using immunity debugger. 

On **Thursday**, I met with the team and Devin. Updated Devin in person with my progress and what's been going on. He wants me to take a pause on the buffer overflow for now since it was more of a long term project anyways and to shift gears towards the redeployment of past semesters' target boxes. Also, my storyboard for buffer overflow will need to be redone at some point as it will actually be on the Rivendell range instead of the Gondor range. 

On **Friday**, I uploaded my Sprint 1 report and Demo along with also updating my GitHub.

On **Saturday**, I began with working on creating a base image for Devin of Ubuntu server 22. It was a little difficult finding the correct ISO because it is still in beta, but I eventually found it. Installed the OS, created a deployer account, installed apache2, MySQL, and php packages (LAMP Stack) on the box. I messaged Devin on GitHub about it and asked if he had any questions about the box or if he wanted anything else on it before extracting it as an OVF for him to deploy in our environment. Planning to enjoy my Sunday and get back to work on this next week along with starting the redeployment of previous target servers.