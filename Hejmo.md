Bonvenon al la vikio de motioneye.eo!

# Kio estas motionEye.eo?

motionEye.eo estas forko de [motionEye](https://github.com/ccrisan/motioneye) tradukita al esperanto kaj kun plurlingva subteno.  
La subtenataj lingvoj estas la franca kaj la angla.

Pli da informoj (sed en la angla) troveblas ĉe la [vikio de motionEye](https://github.com/ccrisan/motioneye/wiki)

# Instalado sur Raspbian

    sudo ./debian_install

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
    sudo pip3 install .
    sudo systemctl start motioneye
    
