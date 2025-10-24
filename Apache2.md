# Apache2-webpalvelimiin
Siirrä Marzipanon viennistä `app-files`-hakemisto virtuaalikoneen käyttäjän kotihakemistoon esim. WinSCP:llä.

Luodaan projektille kansio `/var/www`:hen ja annetaan sille oikeudet. `$USER` muuttuu enteriä painaessa tällä hetkellä käytössä olevan käyttäjän tunnukseksi, joten varmistu, ettet ole roottina:
```
sudo mkdir /var/www/panoraama
sudo chown -R $USER:$USER /var/www/panoraama
sudo chmod -R 755 /var/www/panoraama
```

Siirrytään `app-files`-hakemistoon ja siirretään sen sisältö tuonne juuri luotuun hakemistoon. Huomaa komennon viimeinen kauttaviiva!!!
```
cd app-files
mv * /var/www/panoraama/
```

Siirrytään Apachen konfiguraatiohakemistoon ja sen jälkeen sen `sites-available`-hakemistoon:
```
cd /etc/apache2
cd sites-available
```

luodaan sivustolle seuraavanlainen konfiguraatiotiedosto käyttämällä `nano panoraama.conf`:
```
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/panoraama
    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

otetaan sivusto käyttöön seuraavalla komennolla:
```
sudo a2ensite panoraama
```

ja poistetaan oletussivusto pois käytöstä:
```
sudo a2dissite 000-default
```

lopuksi uudelleenkäynnistetään palvelinohjelmisto:
```
sudo systemctl reload apache2
```

---

Ohjeen luonnissa käytetty DigitalOceanin Debian ja Apache -opasta: https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-debian-11#step-5-setting-up-virtual-hosts-recommended 

---

> [!TIP]
> vinkki: muuta Marzipanon raivostuttavan hidas sekunnin kestävä häivytys 100 millisekuntiin seuraavasti:
> ```
> sed -i.orig 's/transitionDuration:1e3,/transitionDuration:100,/g' /var/www/panoraama/vendor/marzipano.js
> ``` 