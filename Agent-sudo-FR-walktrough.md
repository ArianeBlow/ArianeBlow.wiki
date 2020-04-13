# **CTF Agent-sudo FR walktrough de TryHackMe.com**

Les outils : 
nmap
gobuster
BurpSuite
FileZilla
Stegosuite
StegCracker (https://github.com/Paradoxis/StegCracker)
binwalk
zip2john
THC-hydra
hashcat
exploit-db
CERVEAU

## foot/finger-printing

Le CTF est noté en "facile", on se doute donc qu'il n'y à ni firewall ni IDS/IPS ou autre fail2ban sur la machine cible, j'ai donc lancé un scann plutôt agressif sur la machine.

scann nmap : 

<a href="https://zupimages.net/viewer.php?id=20/16/g8ug.png"><img src="https://zupimages.net/up/20/16/g8ug.png" alt="" /></a>

3 ports ouverts, FTP,SSH et HTTP.

## énumérations

Je lance un brut-force sur les DIR du site avant de m'y rendre avec gobuster (j'utilise la list common.txt, j'ai trop souvent été déçus par les "small-list" !).

scann gobuster : 

![go go !](https://zupimages.net/viewer.php?id=20/16/a5jx.png)

Le site : 
Sur la page on peux lire : 

![Da fvck ?](https://zupimages.net/viewer.php?id=20/16/in1h.png)

Les infos : Je vais devoir trouver un "codename" que je vais mettre à la place d'un user-agent pour accéder à la page dont j'ai besoin pour avancer dans le CTF, je voie la signature plus bas de "Agent R", nous avons donc un indice sur la convention de nommage. 
Je vais donc utiliser BurpSuite et le mode intruder pour brut-forcer (mode sniper) cette variable et trouver la lettre de mon "Agent" (on peu le faire à la main mais j'ai pas envie de me taper 25 voir 50 (MAJ et minuscule) caractères à la main).

Donc une wordlist avec l'alphabet en MAJ et min, je me mets derrière le proxy Burp^Suite, je refresh ma page, j'envoie la requête dans l'intruder, je prepare la variable, mon payload et je lance. 

Burpsuite requête & réponse : 
![](https://zupimages.net/viewer.php?id=20/16/084o.png)

![Gotcha One](https://zupimages.net/viewer.php?id=20/16/u1ne.png)

J'obtiens donc un prénom qui est très certainement un login et visiblement il utilise un MDP pourrit, il y a un FTP et un SSH ouvert ? Le temps est venu d'utiliser The Hacker Choice : Hydra.

Brut-force : 
Je commence par le FTP (ont sait jamais avec le SSH, il peut quand même il y avoir une limite de tentatives de connexions, je ne le fais qu'en dernier recours pour éviter de me faire sauter mon IP par un fail2ban des familles par exemple, le FTP lui est bien plus fragile et c'est un bon premier choix pour ce type d'exercice).

Hydra : 

![CMD](https://zupimages.net/viewer.php?id=20/16/ddj1.png)
![](https://zupimages.net/viewer.php?id=20/16/qrq9.png)

Allons voir ce qu'il se passe sur le FTP (j'utilise FileZilla, parce qu'il est simple et que j'ai pas besoin de plus ! Il sait afficher les dossiers et fichiers cachés donc, allons y)

FileZilla : 

Je DL le tout, j'ai donc 1 TXT et 2 photos. 

![FTP content](https://zupimages.net/viewer.php?id=20/16/j2fc.png)
![](https://zupimages.net/viewer.php?id=20/16/5wvo.png)

J'ai donc 2 images avec de la stego, je vais utiliser Stegosuite pour voir ce qu'il y a la dedans : 

![](https://zupimages.net/viewer.php?id=20/16/g22t.png)

Il fallait s'en douter, pour extraire ce qui il y a dedans, va me falloir un MDP. 
Je vais sortir des outils traditionnels de Kali, un petit script Python permet de brut-forcer ce MDPs, je m'en sert pour ainsi dire quasiment jamais mais dans ce cas très précis, il va être parfait. 'StegCracker' est vraiment à mettre dans votre boite à outils si ce n'est pas déjà fait (le lien dans la liste des outils utilisés).

![](https://zupimages.net/viewer.php?id=20/16/e37z.png)
![](https://zupimages.net/viewer.php?id=20/16/wpzq.png)

J'ai un nouveau LOGIN et un nouveau MDP, dans le même temps j'ai utilisé binwalk sur la seconde photo, il s'avère qu'il y a un ZIP dedans. j'ai utilisé zip2john pour avoir le hash et hashcat pour casser le hash, il s'avère qu'au final, l'on n'extrait que le MDP que j'ai déjà trouvé avec 'StegoCracker', je mets quand même la petite méthode parce que ca reste intéressent : 

Extract du ZIP avec binwalk :  

![](https://zupimages.net/viewer.php?id=20/16/u8u5.png)

zip2john : 
![](https://zupimages.net/viewer.php?id=20/16/l937.png)

hashcat : 
![](https://zupimages.net/viewer.php?id=20/16/eb4a.png)

Je tombe sur un doc TXT, ou il y a une string en base 64, toi même tu sais "echo <string> | base64 -d" et vous aurez le MDP pour ouvrir le second fichier qu'on à déjà cassé avec 'StegoCracker'.

*********************
GET SHELL ! 

On peut se connecter via SSH avec le nouveau USER/MDP, j'arrive tout de suite sur l'user flag dans /home/<username>

![](https://zupimages.net/viewer.php?id=20/16/42qj.png)

(je ne vais pas ici répondre à une question sur le CTF, mais faire l'escalade de priv' et choper le root flag, à vous de vous débrouiller pour comprendre le petit "défis", si vous n'y arrivez pas, try harder !)

PrivESC : 

Voyons si je suis suodeur, et voyons s'il ne se cache pas un petit bin que je pourrais exploiter ! 

![](https://zupimages.net/viewer.php?id=20/16/v1t7.png)

Pas de chance, quoi que ... Je fais une recherche avec mon meilleurs ami google et en premier lien, je trouve le sésame sur exploit-db (https://www.exploit-db.com/exploits/47502)

Deming à dit "plan/do/check/act" alors faisons !

![](https://zupimages.net/viewer.php?id=20/16/bp20.png)

Allons dans le dossier de monsieur root pour capturer le root flag : 

![](https://zupimages.net/viewer.php?id=20/16/shav.png)

Game Over !
