# VirtualCampus

## Virtuaalikoneen asetukset

| Asetus | Arvo |
|---|---|
konenimi | `virtualcampus`
verkkoalue | `starasoft.intra`
root-käyttäjän salasana | `Q2werty7`
ensimmäinen käyttäjä | Virtual Manager
ensimmäisen käyttäjän tunnus | `virtual`
IP-osoite | `192.168.231.102/24`
DNS-palvelimet | `10.66.0.2` `10.66.0.3`
Reititin | `192.168.231.2`

Virtuaalikone toimii `vmnet2`-verkossa, jossa ei ole DNS-palvelua tai DHCP-palvelinta. Verkossa on NAT-palvelin, joka mahdollistaa internetin käyttämisen.

> :warning: VMWaresta pitää valita erikseen verkkokortiksi Custom `vmnet2`, vaikka se on määritelty NAT-verkoksi. NAT-valinta käyttää alkuperäistä `vmnet8`-verkkoa.