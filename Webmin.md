# Webmin-hallinta
Sivuston sisältöjen ja palveluiden hallintaa varten palvelimeen asennettiin Webmin-sovellus. Seuraavissa ohjeissa asennus tehdään `sudo`-käyttäjänä

Sovelluksen asentaminen tapahtuu seuraavasti:

Lisätään `curl`-järjestelmään:
```shell
sudo apt install curl
```

Haetaan tarvittavat komponentit ja asennusskriptit:

```shell
curl -o webmin-setup-repo.sh https://raw.githubusercontent.com/webmin/webmin/master/webmin-setup-repo.sh
sudo sh webmin-setup-repo.sh
```
Varsinainen asennus tehdään komennolla:

```shell
sudo apt-get install --install recommends webmin usermin
```



