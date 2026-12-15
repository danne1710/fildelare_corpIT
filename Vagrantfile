Vagrant.configure("2") do |config|
  config.vm.box = "bento/oraclelinux-9"

  config.vm.provider "virtualbox" do |vb|
    vb.memory = 1024
    vb.cpus = 1
  end

  # NFS-servern
  config.vm.define "nfs-server" do |server|
    server.vm.hostname = "nfs-server"
    server.vm.network "private_network", ip: "192.168.56.10", virtualbox__intnet: "corpit"
  end

  # Klient 1
  config.vm.define "client1" do |c1|
    c1.vm.hostname = "client1"
    c1.vm.network "private_network", ip: "192.168.56.11", virtualbox__intnet: "corpit"
  end

  # Klient 2
  config.vm.define "client2" do |c2|
    c2.vm.hostname = "client2"
    c2.vm.network "private_network", ip: "192.168.56.12", virtualbox__intnet: "corpit"
  end
end



