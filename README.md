# Laurzya Studio

Couper et coller ses vidéos, ajouter titres, transitions, musique, bruitages et voix, changer leur format et retoucher ses photos. Gamme [Laurzya](https://laurzya.com).
Sans compte ni publicité, et rien n'est envoyé sur internet. Français, English, español.

**Mac (Intel et Apple Silicon, macOS 12 ou plus récent)** : ouvrir `laurzya-studio_latest_universal.dmg` :
https://raw.githubusercontent.com/Laurzya/laurzya-studio-releases/main/laurzya-studio_latest_universal.dmg

L'application n'est pas signée par Apple : au premier lancement, aller dans Réglages Système, Confidentialité et sécurité, puis « Ouvrir quand même ».

**Windows 11 (64 bits)** : [laurzya-studio_latest_x64-setup.exe](https://raw.githubusercontent.com/Laurzya/laurzya-studio-releases/main/laurzya-studio_latest_x64-setup.exe)

L'installateur n'est pas encore signé : si Windows affiche un avertissement, « Informations complémentaires », puis « Exécuter quand même ».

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

**FreeBSD 15.1** (en root)
```
fetch -o /tmp/laurzya-studio.pkg https://raw.githubusercontent.com/Laurzya/laurzya-studio-releases/main/1.1.1/laurzya-studio-1.1.1-freebsd-amd64.pkg
pkg install -y webkit2-gtk_41 gtk3 xdg-utils polkit ffmpeg libheif gstreamer1-libav gstreamer1-plugins-good gstreamer1-plugins-bad gstreamer1-plugins-core gstreamer1-plugins-pulse
pkg add -f /tmp/laurzya-studio.pkg
```

**OpenBSD 8.0** (en root ; le nom du fichier doit rester le même)
```
ftp -o /tmp/laurzya-studio-1.1.2.tgz https://raw.githubusercontent.com/Laurzya/laurzya-studio-releases/main/1.1.2/laurzya-studio-1.1.2.tgz
pkg_add -r -D unsigned /tmp/laurzya-studio-1.1.2.tgz
```
Pour enregistrer sa voix, OpenBSD demande d'autoriser le micro : `sysctl kern.audio.record=1`.

L'application prévient ensuite quand une nouvelle version existe.

Utilise les logiciels libres FFmpeg et libheif. Les versions Mac, Windows et Fedora contiennent [jellyfin-ffmpeg](https://github.com/jellyfin/jellyfin-ffmpeg/releases/tag/v7.1.4-3) 7.1.4-3 (GPL), sans modification. © 2026 Laurzya.
