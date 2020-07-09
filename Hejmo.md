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

## Instalu la servon

    sudo debian_install

Motioneye nun estas atingebla sur la haveno 8765: http://localhost:8765/ (aŭ http://IP_aŭ_nomo:8765/ de alia stacio en la loka reto). La uzanto defaŭlta estas "admin", sen pasvorto.


# Ŝanĝu la komencan skripton al alia lingvo

Se vi volas, ke motioneye uzu lingvon krom la defaŭlta lingvo: modifu la dosieron "/etc/systemd/system/motioneye.service", malkomentante la linion "#Environment=LANGUAGE=en" (forigu la "#" kaj anstataŭigu "en" laŭ via lingvo)

    sudo nano /etc/systemd/system/motioneye.service
    sudo systemctl daemon-reload
    sudo systemctl restart motioneye
    
# Ĝisdatigo
    cd motioneye.eo
    git pull
    sudo systemctl stop motioneye
    sudo pip install .
    sudo systemctl start motioneye
    






