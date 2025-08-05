# 🔁 Cisco Packet Tracer - Lab RIP avec 3 routeurs

Ce laboratoire simule le **protocole de routage RIP** sur un réseau de 3 routeurs interconnectés via Cisco Packet Tracer. Il montre comment partager dynamiquement les routes entre plusieurs réseaux en utilisant **RIPv2**.

## 🎯 Objectifs du lab

- Configurer le protocole RIP sur trois routeurs.
- Échanger dynamiquement les routes entre plusieurs réseaux distants.
- Vérifier la connectivité entre les deux LAN via RIP.

## 🗺️ Topologie du réseau


- **Réseau LAN gauche** : 192.168.10.0/24 (PC0, PC1, PC2)
- **Réseau LAN droit** : 192.168.20.0/24 (PC3, PC4, PC5)
- **R2 – R3** : 10.10.10.0/30
- **R3 – R1** : 20.20.20.0/30

## ⚙️ Configuration RIP (extrait)

### R1
```bash
router rip
version 2
no auto-summary
network 192.168.20.0
network 20.20.20.0
### R2
router rip
version 2
no auto-summary
network 192.168.10.0
network 10.10.10.0
### R3
router rip
version 2
no auto-summary
network 10.10.10.0
network 20.20.20.0

###  Commandes utiles à tester
ping entre un PC du LAN gauche et un PC du LAN droit.

show ip route sur chaque routeur pour vérifier les routes RIP.

traceroute pour suivre le chemin entre les PC

