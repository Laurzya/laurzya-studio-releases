# Laurzya Studio

Couper et coller ses vidéos, ajouter titres, transitions, musique, bruitages et voix, changer leur format et retoucher ses photos. Gamme [Laurzya](https://laurzya.com).
Sans compte ni publicité, et rien n'est envoyé sur internet. Français, English, español.

**Mac (Intel et Apple Silicon, macOS 12 ou plus récent)** : ouvrir `laurzya-studio_latest_universal.dmg` :
https://raw.githubusercontent.com/Laurzya/laurzya-studio-releases/main/laurzya-studio_latest_universal.dmg

L'application n'est pas signée par Apple : au premier lancement, aller dans Réglages Système, Confidentialité et sécurité, puis « Ouvrir quand même ».

**Debian 13 / Laurzya Linux**
```
wget https://raw.githubusercontent.com/Laurzya/laurzya-studio-releases/main/laurzya-studio_latest_amd64.deb
sudo apt install ./laurzya-studio_latest_amd64.deb
```

**Fedora 45**
```
wget https://raw.githubusercontent.com/Laurzya/laurzya-studio-releases/main/laurzya-studio-latest.x86_64.rpm
sudo dnf install ./laurzya-studio-latest.x86_64.rpm
```

L'application prévient ensuite quand une nouvelle version existe.

Utilise les logiciels libres FFmpeg et libheif. Les versions Mac et Fedora contiennent [jellyfin-ffmpeg](https://github.com/jellyfin/jellyfin-ffmpeg/releases/tag/v7.1.4-3) 7.1.4-3 (GPL), sans modification. © 2026 Laurzya.
