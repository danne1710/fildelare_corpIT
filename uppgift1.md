

Miljön består av tre VM:ar med Oracle Linux 9 på ett internt nätverk:
- nfs-server – 192.168.56.10
- client1 – 192.168.56.11
- client2 – 192.168.56.12

# Server
1. Installerade `nfs-utils`, som innehåller NFS-tjänsten.
2. Skapade den delade mappen `/srv/nfs/delat` och gav alla skrivrätt
   (chmod 777 – en förenkling för labben).
3. Lade till mappen i `/etc/exports` så att hela nätverket
   192.168.56.0/24 får läs- och skrivrätt.
4. Startade och aktiverade tjänsten med systemctl enable --now nfs-server
   och läste in exporten med exportfs -rav.
5. Öppnade brandväggen för tjänsterna nfs, rpc-bind och mountd.

# Klienter
1. Installerade `nfs-utils` på båda klienterna.
2. Skapade monteringspunkten /mnt/delat.
3. Monterade serverns mapp med
   "mount -t nfs 192.168.56.10:/srv/nfs/delat /mnt/delat".
4. Kontrollerade monteringen med df -h.

# Resultat
Filer skapade från client1, client2 och servern syntes direkt på alla
tre maskiner, vilket visar att den delade mappen fungerar.

