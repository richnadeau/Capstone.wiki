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

### Week 5 (2/14-2/20)

On **Tuesday**, I started working on tweaking the playbook/making sure it works on the Ubuntu 22 server. The playbook needed some tweaking as php was updated and I needed to make sure that any download commands or "box specific" commands were taken out and replaced with some which would work with the base image. After a few hours of trial and error working with new Ansible modules, I got the playbook to successfully run with no errors. Unfortunately, even though the playbook ran, phpmyadmin was not running properly on the target box. Going to look into this tomorrow to see if I can install it manually.

On **Wednesday**, I looked into trying to install phpmyadmin manually and troubleshooting why it was not working. After doing some digging, I ended up turning on logging for PHP to see if any PHP errors were being thrown out. Turns out, the syntax for PHP was an issue for the version of PHP that was installed on the Ubuntu 22 server. This may be a widespread issue for any web app that uses PHP that we made last semester, so I am going to ask Devin if I can try to change the version of PHP on Ubuntu 22 server base image I made.

On **Saturday**, I met with Devin via office hours to discuss the PHP situation going on with the base image. He agreed that I should try to downgrade PHP on the Ubuntu 22 server in order for the vulnerable phpmyadmin version to work. He also suggested that it might not work and that if it doesn't I can go back to working with Ubuntu 20 as a base image. I will be working on this tomorrow.

On **Sunday**, I worked on trying to downgrade PHP on the Ubuntu 22 server base image so that our vulnerabilities will not be affected by it during redeployment. Unfortunately, I was unable to find compatible packages for previous versions of PHP for Ubuntu 22 Server. I went back to Ubuntu 20 and had an easier time setting that up with the correct packages. My playbook needed a little bit of a tweak, but after that it ran without errors and vulnerable version of phpmyadmin was running successfully on the Ubuntu 20 server. I updated Devin on his KANBAN board and asked if he wanted me to install some more packages on the base image so we can run MySQL queries via the Ansible playbook (might be pretty clutch for some of the redeployments). Planning on updating nancurunir playbook and flags this upcoming week.

### Week 6 (2/21-2/27)

On **Wednesday**, the team met minus Devin and we talked about our progress and what we are planning on doing for Sprint 2. I explained to the team that I've met with Devin during his office hours on Saturday and am shooting to have the base Ubuntu 20 server done soon. 

On **Thursday**, I met with the the team and updated Devin with my progress. He was a little disappointed with the team's progression so far so I planned to work on the project for an extended time tonight.

On **Thursday Night/Friday Morning** I was able to get the Ubuntu 20 base image complete and sent out to Devin for him to deploy in the environment. The two big things I added was PyMySQL (so that we can run SQL Queries remotely if needed for a vulnerability) and a deployer mysql user. I also made sure all shell and mysql history was cleared before sending it over to Devin. Hopefully the OVF deploys fine in the environment. I was also able to change nan-curunir's Ansible playbook and inventory so that passwords are changed, flags are changed, and SQL Queries are ran. Running SQL queries via Ansible took me a little bit to understand and get working, but once I did get the syntax right it worked great and I will definitely be using it in the future! Checked/edited the documentation for nan-curunir as well to make sure it was accurate still. Updated Devin with the changes I made to the playbook/inventory and sent him over the base Ubuntu 20 Server OVF file.

### Week 7 (2/28-3/6)

On **Wednesday**, I met with Mohammed via Google Meets so that he could show me his vulnerability. It looked great so I told him to send me set up documentation so that I can write an Ansible playbook for its deployment. While he did that, I worked on testing my newly deployed base Ubuntu image on VCenter. It worked great as nan curunir was able to be deployed onto there with no problems. However, Mike ended up reaching out to me saying he needed more php packages installed on the base Ubuntu image. We will discuss this with Devin tomorrow. Mohammed got back to me with the documentation too, I will start on working on the Ansible playbook for this ASAP.

On **Wednesday Night/Thursday Morning**, I began working on the playbook for Mohammed's vulnerable Gitea server. I ended up calling the Gitea server "Misty Mountains" as Arwen was a sudo user on the box. I almost was able to complete the playbook, but got stopped at trying to run the curl commands, as well as trying to install vsftpd packages (w/o Internet). Will ask for guidance on what to do for those tomorrow during our meeting.

On **Thursday**, I met with Devin and the team and we discussed our progress. I will need to update the base image of Ubuntu on VCenter to install the rest of the php packages Mike requested. Devin recommended using a bash script to run the curl commands to finish installing Gitea, which is a pretty good idea I will try next time I work on it. I will have to figure out the best way to install vsftpd on the box on my own which is ok, I have a couple ideas in mind.

On **Friday**, I updated the base Ubuntu image and pinged Devin about it. He should be pulling off of the base snapshot I have of the Ubuntu instance in my student folder to create the new base Ubuntu image for us to deploy on soon. I updated Mike on the status of it as well. I did my video for Sprint 2 demo that was due on Sunday as well since I will not get much if any time to work on Capstone this weekend due to a family event that I am travelling home for.

### Week 8 (3/7-3/13)

On **Wednesday**, I got on a call with Mohammed to see what was wrong with my Ansible playbook so that we could finish the deployment of Misty Mountains for Devin on time. After some troubleshooting, we figured out that I forgot to run the bash script that sets up vsftpd and that the password be tried to set the gitea password to was invalid. After making these changes, we successfully deployed the box with the vulnerable Gitea version and vsftpd on VCenter which was a huge success. After doing that and updating Devin's Github, I went to help Mike with his Ansible for Bree. Showed him proper Ansible playbook/inventory syntaxes and what packages he needed installed to run them. We plugged away at the playbook, but decided to take a break. He said he should be good to work on and finish it on his own time now.

On **Thursday**, I focused on cleaning up my Github project board and updating issues that were open. I decided to close redeployment issues that were all set and just ready to be redeployed as they might be there for a while and I can always just reopen the issue if Devin needs changes. Before the end of spring break, I will need to have Prancing Pony redeployed and documentation updated on Devin's Github for both Prancing Pony and Misty Mountain. Will not be able to work on these until Monday or Tuesday, as I will be in Montreal until then.

### Spring Break Week (3/14-3/20)

On **Thursday** over Spring Break, I worked on the redeployment of Prancing Pony today. Did not run into many issues and sent Devin an update when I finished it. He got back to me quickly saying that he wanted a different username and password to be used for this vulnerable box. I sent Mike a message to see if he had a password that students would breach after they exploit his box and am awaiting a response. I will still need to test the playbook on the VCenter environment too to make sure it runs properly.

### Week 9 (3/21-3/27)

On **Tuesday**, I met with Joe and the team to update our progress on the current Sprint. I got a message from Devin saying that he needs a base Windows 10 image for the VCenter environment. I ended up altering the one he already had by removing the "champuser" user, adding a local admin "deployer" user, updating the box, and finally installing OpenSSH server onto the box. I got in touch with Mike and he said he does not have a password for me to use for PrancingPony. I ended up using a different one instead used for the "gloin" box that students should have breached in a previous lab. I changed my playbook around to reflect this change and updated Devin on it. I've also tested my playbook on my Base Windows 10 image I made and it deployed with no issues. It should now be good for deployment.

On **Wednesday**, I officially deployed PrancingPony to VCenter and it is now ready for exploit. Made an "exploit ready" snapshot for Devin as well and updated him on this progress. Will touch base with the team and Devin tomorrow during our meeting.

On **Thursday**, the team met with Devin. He wants me to look into a SQLinjection. He also wants me to tests Mike's exploit out. Also, he wants me to change Misty Mountains playbook as one of the files will now be pulled from our "rocky" file server since it is over 100 MB in size. I will start work on this over the weekend and get the ball rolling.

On **Friday**, unfortunately cyber.local was down so I didn't get to do much besides communicate with Mike when he was going to be able to deploy his Bree box that I need to test onto VCenter (when it comes back up).

On **Sunday**, cyber.local crashed again as I was working on it freezing my VMs. Didn't get to do much today because of that. Hoping that when Tuesday comes around cyber.local will be more stable again.

### Week 10 (3/28-4/3)

On **Monday**, I was able to start researching into different SQL injections. A vulnerable version of MySQL Squid Access Report caught my eye and it is a SQL injecting/cross-site script so I think that would be fun to work on. I forwarded the links to the CVE to Devin to get confirmation this is something I should work on.

On **Tuesday**, I finally was able to work with Mike on testing PrancingPony and Bree for the range. He deployed Bree onto a box and I was able to successfully test that it works as intended and is ready for range deployment. He then tested my PrancingPony box to confirm that it was working as intended as well and is good to be deployed on the range too. After this, I started working on setting up a CentOS7 box to work on for the SQL injection next time I get to work on capstone in the lab. I also made a few changes to polish the MistyMountains playbook today as well so that it pulls the Gitea file from the "Rocky" file server Devin set up instead of pushing it from the local machine.

On **Thursday**, we met with the team to get a few updates. I got the go ahead to work on the SQLInjection on CentOS7. I will also need to create a Windows 8 base image for Dan's vulnerable box and automate his vulnerability. I talked to Devin to ask when the best time would be to deploy MistyMountains for him to test it and we could do that after the meeting. After the meeting, I deployed MistyMountains on a base Ubuntu image on VCenter and got the ok from Devin that it is good to go for the range.

On **Saturday**, I decided to be proactive and create a Windows 8.1 base image for the range to use. I finished this, exported as an ovf, uploaded the files to our shared Google Drive OVA folder, and pinged Devin about it so he was made aware of it. This needed to be done for Dan's vulnerability that I will need to automate soon. I messaged Dan on Mattermost and am awaiting for a response so that I can start working on the playbook for it when I get a chance.

### Week 11 (4/4-4/10)

On **Monday**, I caught up with Dan and he told me he was still plugging away at his Windows 8 exploit and documentation for it, he said he'll keep me updated so I will wait on that for now and work on other things. Started working on the SQL injection box with CentOS7 box with no luck on the Squid Access Report today. I got close (I think) to getting it working, but am having problems with the service trying to connect with the local SQL database. Tried multiple different troubleshooting methods including creating new accounts, trying different password, allowing more services through firewall-cmd, with no luck. I will come back to this tomorrow and see if I can get this web app up and running.

On **Tuesday**, I continued to plug away on getting my SQL injection box up and running. So far, another day of no luck getting that up and running. Deciding to pivot to another SQL injection web app tomorrow if I cannot get this working later tonight.

On **Wednesday**, I tried pivoting to another SQL injection vulnerable app. I tried working on a couple different ones including a vulnerable version of YouPHPTube and Jobberbase. It's difficult to find documentation online for how to set up any of these web services up especially since most of the apps seem to have been discontinued or changed completely into something else. I am going to ping Devin for some help/recommendations on this before I dig myself in a deep hole with research this late in the game.

On **Thursday**, we had our meeting with Devin. He let me know that my Windows 8.1 base image was unable to upload and to try and remove as many excess options as I could to see if that'll work. He gave me a specific SQL injection to look into when I get a chance so I will do that next week. He also said he will be testing out nancurunir and Mistymountains and let me know if anything is wrong with them. When I got back to my apartment after the meeting. I removed excess options from the base Windows 8 VM (floppy disk, CDROM, sound card, etc.) and reuploaded it to our Google Drive in the hopes that it will help the import process and fix any incompatibilities. Devin also messaged me saying something was wrong with the Mistymountains box and nancurunir boxes. I will look into that tomorrow.

On **Friday**, I looked at my Mistymountains and Nancurunir playbooks. I forgot to add a couple plays to make a binary accessible to anyone on the box for Mistymountains so that they could escalate, so I added that play in. For Nancurunir, I forgot to make a directory writable, I added in a play to make sure it was writable. I redeployed both of these boxes and pinged Devin so that he can test them when he gets a chance. He then got back to me saying I will need to update some OS account passwords so that they can be crackable if students wanted to try and do that.

On **Saturday**, I used rsmangler to create OS account user passwords so that students can then be able to crack the passwords. Updated all playbooks and passwords on our shared spreadsheet and cyber Github.

### Week 12 (4/11-4/17)

On **Tuesday**,  I worked on trying to get a vulnerable version of TeemIP (the vulnerability Devin suggested to me) working on CentOS7. I found a useful install guide on how to do it, but it is a little out dated as I was met with errors described in the issue on my project board. Plugged away at a bunch of these issues and eventually got stuck on the final installation part. I think it may be easier to install this on a later OS, so next time I will try to install this on CentOS8 or Rocky 8 so I can have updated versions of mysql, httpd, php, etc.

On **Thursday**, I met with Devin and the team and updated him on my progress with TeemIP vulnerability. He agreed I should try putting this on a Rocky distro of Linux. I will try and do this sometime this weekend if time allows for it since I will be home. I also sent over Devin a Windows 8 32-bit ISO to see if we can set that up in VCenter properly as the OVA/OVF files are not importing correctly.

On **Sunday**, I installed Rock 8.4 onto a VM and made a base image out of it. I have never used Rocky before but it seems to be eerily similar to CentOS. Using my CentOS knowledge, I was able to catch onto Rocky in no time. I tried setting up TeemIP again with no luck tonight as I kept getting thrown 500 errors and I could not find logs for them. SELinux was set to permissive which was an issue with CentOS7 and all the packages I installed for the other version were installed here. I will look into this tomorrow.

### Week 13 (4/18-4/24)

On **Monday**, I was able to get TeemIP installed as I was missing the php-zip and php-json packages for it to work last night. I will need to document the set up, but first I need to find time to try and exploit this vulnerability to ensure that it works.

On **Wednesday** I attempted to try and exploit TeemIP. I imported the Metasploit module given on exploit-db for this vulnerability, but it kept returning that this version of TeemIP is not vulnerable and quitting the exploit. Tried installing a different vulnerable version of TeemIP with the same results. Will have to update Devin on this tomorrow to let him know my progress.

On **Thursday**, we had our meeting with Devin in the morning and I updated him with my progress on the TeemIP command injection vulnerability. He suggests taking out the version checker in the Metasploit module and trying to rerun it. I will try that next time I work on it. He also wants me to redeploy "prancingpony", which I will do as soon as possible.

Later on, I double-checked and then deployed "prancingpony" onto the range and pointed Devin in the direction of it. That should be good to go now.

On **Saturday**, I finally got the exploit working for TeemIP. Removing the version checker part of the Metasploit module seemed to have done the trick. Turns out that the checker did not account for minor versions of TeemIP, causing the checker to not work. I pinged Devin to let him know this is now working and will do documentation for this tomorrow.

On **Sunday**, I finished documentation for setting up a vulnerable version of TeemIP on a Rocky server. The sprint 4 demo video has also been submitted showing a successful exploit of TeemIP, documentation, and what I have left. This next week, I will need to try and get ansible working for this along with a story board and a way for students to escalate privileges with this exploit. 