
Bienvenue sur le wiki motioneye.eo!

# Qu'est-ce que motionEye.eo?

motionEye.eo est un fork de [motionEye](https://github.com/ccrisan/motioneye) traduit en espéranto et avec un support multilingue.
Les langues prises en charge sont le français et l'anglais.

Plus d'informations (mais en anglais) peuvent être trouvées sur le [wiki motionEye](https://github.com/ccrisan/motioneye/wiki)

# Installation sur Raspbian buster

    sudo ./debian_install

Motioneye est maintenant accessible sur le port 8765 : http://localhost:8765/ (ou http://IP_ou_nom:8765/ depuis un autre poste du réseau local.) L'utilisateur par défaut est «admin», sans mot de passe.

# Changer la langue

Si vous souhaitez que motioneye utilise une langue autre que la langue par défaut du système : modifiez le fichier "/etc/systemd/system/motioneye.service" en décommentant la ligne "#Environment=LANGUAGE=en" (supprimez le "#" et remplacez "en" par le code de votre langue)

    sudo nano /etc/systemd/system/motioneye.service
    sudo systemctl daemon-reload
    sudo systemctl restart motioneye

# Mise à jour

    cd motioneye.eo
    git pull
    sudo systemctl stop motioneye
    sudo pip3 install .
    sudo systemctl start motioneye
    