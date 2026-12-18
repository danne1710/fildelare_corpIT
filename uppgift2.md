#Uppgift 2 – Vagrant

Istället för att skapa VM:arna manuellt använde jag Vagrant på min
hostdator (Mac med Apple Silicon) för att spinna upp tre VM:ar från
en enda konfigurationsfil, `Vagrantfile`. Det gör miljön lätt att
återskapa: samma fil ger alltid samma tre maskiner.

#Verktyg
- Vagrant – styr skapandet av VM:arna
- VirtualBox 7.2 – provider som kör VM:arna
- Box: `bento/oraclelinux-9` – Oracle Linux 9, samma OS som CorpIT
  har gått över till

#Vagrantfilen
- En gemensam box och gemensamma resurser (1 GB RAM, 1 CPU) för alla
  maskiner, eftersom labben tillåter svaga VM:ar.
- Tre maskiner definierade med `config.vm.define` (multi-machine):

| Maskin     | Hostname   | IP            |
|------------|------------|---------------|
| Server     | nfs-server | 192.168.56.10 |
| Klient 1   | client1    | 192.168.56.11 |
| Klient 2   | client2    | 192.168.56.12 |

- Fasta IP-adresser på ett privat nätverk, eftersom NFS-servern
  anger i `/etc/exports` vilka adresser som får ansluta.

#Kommandon
- `vagrant up` – skapar och startar alla maskiner
- `vagrant status` – visar maskinernas status
- `vagrant ssh <namn>` – loggar in på en maskin
- `vagrant halt` – stänger av maskinerna utan att radera dem

#Problem och lösning
Första `vagrant up` misslyckades med felet
`vmnet_start_interface returned 1001`. VirtualBox på nyare macOS
kan inte skapa host-only-nätverk, som `private_network` använder
som standard. Jag lade till `virtualbox__intnet: "corpit"` på
nätverksraderna så att maskinerna istället hamnar på ett internt
nätverk mellan VM:arna. Det räcker för NFS, eftersom trafiken bara
går mellan servern och klienterna.

#Resultat
Alla tre maskinerna startar med `vagrant up`, och klienterna når
servern (testat med `ping`).

