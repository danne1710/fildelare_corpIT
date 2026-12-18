# Fildelaren – intern fildelning för CorpIT

CorpIT producerar ut Microsofts produkter för ökad IT-suveränitet och behöver
ersätta OneDrive med en egen fildelning som bara finns på företagets server.
I det här projektet sätter jag upp en NFS-server och två Linuxklienter
som delar samma mapp, med VM:ar som skapas automatiskt med Vagrant.

# Översikt

| Maskin     | IP            | Roll                                  |
|------------|---------------|---------------------------------------|
| nfs-server | 192.168.56.10 | Delar mappen `/srv/nfs/delat`         |
| client1    | 192.168.56.11 | Monterar den delade mappen `/mnt/delat` |
| client2    | 192.168.56.12 | Monterar den delade mappen `/mnt/delat` |

- OS: Oracle Linux 9 (samma som CorpIT använder)
- Verktyg: Vagrant + VirtualBox på en Mac med Apple Silicon

# Highlights

# 1. Tre VM:ar med ett kommando
Alla maskiner definieras i en `Vagrantfile` och startas med `vagrant up`.
Klienterna når servern över ett internt nätverk.

![Alla tre VM:ar körs och client1 når servern](screenshots/vagrant-status-ping.png)

# 2. NFS-servern
Servern delar `/srv/nfs/delat` till hela nätverket via `/etc/exports`,
och brandväggen är öppnad för NFS.

![Konfiguration av NFS-servern](screenshots/nfs-server-setup.png)

# 3. Filerna synkas mellan alla maskiner
Filer som skapas på en klient syns direkt på servern och tvärtom.

![Filer från båda klienterna syns på servern](screenshots/nfs-synk-server.png)

![Filen från servern syns på klienten](screenshots/nfs-synk-klient.png)

# Utmaning
Vagrants standardnätverk (host-only) fungerar inte med VirtualBox på nyare
macOS. Lösningen blev ett internt nätverk mellan VM:arna
(`virtualbox__intnet`).

# Dokumentation
- [Uppgift 1 – NFS-server och klienter](uppgift1.md)
- [Uppgift 2 – Vagrant](uppgift2.md)
- [Reflektioner](reflektioner.md)
