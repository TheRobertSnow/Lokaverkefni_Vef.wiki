# Hvernig á að bæta SSH Key við Digital Ocean droplet
Lenti í vandræðum með að tengja tölvuna mína við droplet með ssh key því að Digital Ocean var að neita ssh lyklinum mínum, þannig að ég ákvað að útskýra hvernig ég leysti það.

## Að búa til SSH Key
Ef að SSH lykillinn virkar ekki hjá þér eins og hann gerði hjá mér þarf að búa til nýan.
   1. Til að búa til SSH key par þarftu að skrifa þetta í Git Bash: `ssh-keygen`
   2. Þá mun tölvan biðja þig um að skrifa inn staðsetningu á tölvuni sem þú vilt geyma lykilinn:

    Generating public/private rsa key pair.
    Enter file in which to save the key (/home/username/.ssh/id_rsa):

   Þú getur valið stað sjálf/ur á tölvunni sem þú vilt geyma lykilinn en ég mæli með því að nota default möppuna með því að ýta á "Enter".
   3.  Ef að þú áttir núþegar SSH lykil mun þetta koma:

    /home/username/.ssh/id_rsa already exists.
    Overwrite (y/n)?

   Þá skrifar þú "y".

   4. Eftir það kemur þetta:

    Created directory '/home/username/.ssh'.
    Enter passphrase (empty for no passphrase):
    Enter same passphrase again: 

   Næst er beðið þig um að skrifa lykilorð fyrir SSH lykilinn. Þetta er eitt auka skref í öryggismálum.
   Það sem þetta gerir er að dulkóða SSH lykilinn svo að ef að hakkarar komast í tölvuna þá geta þeir ekki fengið SSH 
   lykilinn um leið upp í hendurnar. Þá hefur þú tíma til að breyta SSH lyklinum á vefþjóninum. Þetta lykilorð væri notað 
   í hvert sinn sem að þú skráir þig inn á serverinn með SSH lyklinum.
   Ef að þú villt ekki nota lykilorð fyrir SSH lykilinn þá sleppirðu því að skrifa og ýtir á "Enter".
   Ef að þú villt lesa meira um kosti við að hafa lykilorð getur þú lesið um það [hér](https://security.stackexchange.com/questions/58457/what-benefit-is-there-to-adding-a-password-to-your-ssh-key).

   5. Nú ættir þú að fá eitthvað sem lýtur svona út:

    Your identification has been saved in /home/username/.ssh/id_rsa.
    Your public key has been saved in /home/username/.ssh/id_rsa.pub.
    The key fingerprint is:
    a9:49:2e:2a:5e:33:3e:a9:de:4e:77:11:58:b6:90:26 username@remote_host
    The key's randomart image is:
    +--[ RSA 2048]----+
    |     ..o         |
    |   E o= .        |
    |    o. o         |
    |        ..       |
    |      ..S        |
    |     o o.        |
    |   =o.+.         |
    |. =++..          |
    |o=++.            |
    +-----------------+

   6. Að lokum skrifar þú þetta til að fá lykilinn: `cat ~/.ssh/id_rsa.pub`

   Lykillinn ætti að lýta svona út
    
    ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABAQDNqqi1mHLnryb1FdbePrSZQdmXRZxGZbo0gTfglysq6KMNUNY2VhzmYN9JYW39yNtjhVxqfW6ewc+eHiL+IRRM1P5ecDAaL3V0ou6ecSurU+t9DR4114mzNJ5SqNxMgiJzbXdhR+j55GjfXdk0FyzxM3a5qpVcGZEXiAzGzhHytUV51+YGnuLGaZ37nebh3UlYC+KJev4MYIVww0tWmY+9GniRSQlgLLUQZ+FcBUjaqhwqVqsHe4F/woW1IHe7mfm63GXyBavVc+llrEzRbMO111MogZUcoWDI9w7UIm8ZOTnhJsk7jhJzG2GpSXZHmly/a/buFaaFnmfZ4MYPkgJD username@example.com


## Að bæta við SSH lyklinum á Digital Ocean
* Fyrst byrjum við á því að eyða SSH lyklum af Digital Ocean með því að ýta á account iconið (uppi í hægra horninu), farðu í Settings>Security, undir "SSH Keys" skalt þú fynna SSH lykilinn sem virkar ekki, hægramegin á skjánum ýtirðu á "More" og svo "Delete".
* Svo þarf að eyða dropletinu og búa til nýtt(örugglega hægt að sleppa því en ég var ekki með neitt inná því svo að ég tapaði engu á því).
* Búðu til nýtt droplet án þess að bæta við ssh key.
* Farðu aftur í Settings>Security og ýttu á "Add SSH Key". Þá kemur þessi gluggi.
   ![](https://assets.digitalocean.com/articles/ssh_key_overview/key_prompt.png)

* **Hér seturðu inn lykilinn í gluggann á Digital Ocean.**

   ![](https://assets.digitalocean.com/articles/ssh_key_overview/new_key.png)

## Að virkja SSH lykilinn
Þar sem að við erum með lykilorðs aðgang að dropletinu getum við skrifað þetta: 
    
    cat ~/.ssh/id_rsa.pub | ssh username@remote_host "mkdir -p ~/.ssh && cat >> ~/.ssh/authorized_keys"

Þá verður beðið um aðgangsorðið að vefþjóninum.

    username@111.111.11.111's password:

Eftir það ættir þú að geta skráð þig inn með SSH lyklinum.

    ssh username@111.111.11.111