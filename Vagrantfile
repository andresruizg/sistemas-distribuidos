# -*- mode: ruby -*-
# vi: set ft=ruby :
Vagrant.configure("2") do |config|
  if Vagrant.has_plugin? "vagrant-vbguest"
    config.vbguest.no_install = true
    config.vbguest.auto_update = false
    config.vbguest.no_remote = true
  end

  config.vm.define :clienteUbuntu do |clienteUbuntu|
    clienteUbuntu.vm.box = "bento/ubuntu-22.04"
    clienteUbuntu.vm.network :private_network, ip: "192.168.100.2"
    clienteUbuntu.vm.hostname = "clienteUbuntu"

    # 🔹 Directorio sincronizado cliente
    clienteUbuntu.vm.synced_folder "E:/prueba/proyectoCliente", "/home/vagrant/proyectoCliente"
  end

  config.vm.define :servidorUbuntu do |servidorUbuntu|
    servidorUbuntu.vm.box = "bento/ubuntu-22.04"
    servidorUbuntu.vm.network :private_network, ip: "192.168.100.3"
    servidorUbuntu.vm.hostname = "servidorUbuntu"

    # 🔹 Reenvío de puerto para Jupyter
    servidorUbuntu.vm.network "forwarded_port", guest: 8888, host: 8888

    # 🔹 Directorio sincronizado servidor
    servidorUbuntu.vm.synced_folder "E:/prueba/proyectoservidor", "/home/vagrant/proyectoServidor"
  end
end
