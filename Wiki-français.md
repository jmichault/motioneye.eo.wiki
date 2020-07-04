
Bienvenue sur le wiki motioneye.eo!

# Qu'est-ce que motionEye.eo?

motionEye.eo est un fork de [motionEye](https://github.com/ccrisan/motioneye) partiellement traduit en espéranto et avec un support multilingue.
Les langues prises en charge sont le français et l'anglais.

Plus d'informations (mais en anglais) peuvent être trouvées sur le [wiki motionEye](https://github.com/ccrisan/motioneye/wiki)

# Installation sur Raspbian buster

## Installez ffmpeg et d'autres dépendances pour motion :

    sudo apt-get install ffmpeg libmariadb3 libpq5 libmicrohttpd12

## Installez motion:

    wget https://github.com/Motion-Project/motion/releases/download/release-4.2.2/pi_buster_motion_4.2.2-1_armhf.deb
    sudo dpkg -i pi_buster_motion_4.2.2-1_armhf.deb

note: Raspbian Buster est livré avec la version 4.1 de motion ; il est toutefois recommandé d'installer la version 4.2, comme indiqué ci-dessus

## Installez les dépendances de motioneye :

    sudo apt-get install python-pip python-dev libssl-dev libcurl4-openssl-dev libjpeg-dev libz-dev

## Installez Motioneye

    git clone https://github.com/jmichault/motioneye.eo.git
    cd motioneye.eo
    sudo pip install .

** note: ** Si pillow ne s'installe pas, vous pouvez essayer de l'installer à partir des réseaux officiels en utilisant `sudo apt-get install python-pillow`.

## Préparez le répertoire de configuration:

    sudo mkdir -p /etc/motioneye
    sudo cp /usr/local/share/motioneye/extra/motioneye.conf.sample /etc/motioneye/motioneye.conf

## Préparez le répertoire des médias:

    sudo mkdir -p /var/lib/motioneye

## Ajoutez un script init, configurez-le pour qu'il s'exécute au démarrage et démarrez le serveur MotionEye:

    sudo cp /usr/local/share/motioneye/extra/motioneye.systemd-unit-local /etc/systemd/system/motioneye.service
    sudo systemctl daemon-reload
    sudo systemctl enable motioneye
    sudo systemctl start motioneye

## Changer la langue

Si vous souhaitez que motioneye utilise une langue autre que la langue par défaut du système : modifiez le fichier "/etc/systemd/system/motioneye.service" en décommentant la ligne "#Environment=LANGUAGE=en" (supprimez le "#" et remplacez "en" par le code de votre langue)

    sudo nano /etc/systemd/system/motioneye.service
    sudo systemctl daemon-reload
    sudo systemctl restart motioneye
