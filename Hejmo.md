Bonvenon al la vikio de motioneye.eo!

# Kio estas motionEye.eo?

motionEye.eo estas forko de [motionEye](https://github.com/ccrisan/motioneye) parte tradukita al esperanto kaj kun plurlingva subteno.  
La subtenataj lingvoj estas la franca kaj la angla.

Pli da informoj (sed en la angla) troveblas ĉe la [vikio de motionEye](https://github.com/ccrisan/motioneye/wiki)

# Instalado sur Raspbian

## Instalu ffmpeg kaj aliajn movajn dependojn:

    sudo apt-get install ffmpeg libmariadb3 libpq5 libmicrohttpd12

## Instalu motion:

    wget https://github.com/Motion-Project/motion/releases/download/release-4.2.2/pi_buster_motion_4.2.2-1_armhf.deb  
    sudo dpkg -i pi_buster_motion_4.2.2-1_armhf.deb

noto: Raspbian Buster venas kun motion versio 4.1; estas tamen rekomendinde ke vi instalu version 4.2, kiel indikite supre

## Instalu la dependojn de la deponejoj:

    sudo apt-get install python-pip python-dev libssl-dev libcurl4-openssl-dev libjpeg-dev libz-dev

## Instalu motioneye

    git clone https://github.com/jmichault/motioneye.eo.git  
    cd motioneye.eo  
    sudo pip install .

**noto:** Se pillow ne instalas, vi povas provi instali ĝin el oficialaj retoj per `sudo apt-get install python-pillow`.

## Preparu la agordan dosierujon:

    sudo mkdir -p /etc/motioneye
    sudo cp /usr/local/share/motioneye/extra/motioneye.conf.sample /etc/motioneye/motioneye.conf

## Preparu la amaskomunikilaron:

    sudo mkdir -p /var/lib/motioneye

## Aldonu init-skripton, agordi ĝin por funkcii ĉe ekfunkciigo kaj komenci la servilon MotionEye:

    sudo cp /usr/local/share/motioneye/extra/motioneye.systemd-unit-local /etc/systemd/system/motioneye.service
    sudo systemctl daemon-reload
    sudo systemctl enable motioneye
    sudo systemctl start motioneye

## Ŝanĝu la komencan skripton al alia lingvo

Se vi volas, ke motioneye uzu lingvon krom la defaŭlta lingvo: modifu la dosieron "/etc/systemd/system/motioneye.service", malkomentante la linion "#Environment=LANGUAGE=en" (forigu la "#" kaj anstataŭigu "en" laŭ via lingvo)

    sudo nano /etc/systemd/system/motioneye.service
    sudo systemctl daemon-reload
    sudo systemctl restart motioneye
    






