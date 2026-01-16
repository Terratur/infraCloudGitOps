Vagrant.configure("2") do |config|
  config.vm.box = "GitOpsTp"
  config.vm.define "gitLabServ" do |gitLabServ|
    gitLabServ.vm.box = "almalinux/10"
    gitLabServ.vm.box_version = "10.1.20260110"
    
    gitLabServ.vm.network "forwarded_port",
      guest: 22,
      host: 2201,
      id: "ssh"
    
    gitLabServ.vm.provider "virtualbox" do |vb|
      vb.gui = false
      vb.memory = "16384"
      vb.cpus = "4"
      vb.name = "gitlab"
      vb.customize ["modifyvm", :id, "--pae", "off"]
      vb.customize ["modifyvm", :id, "--ostype", "RedHat_64"]
    end
    installDocker(gitLabServ)
  end
end

def installDocker(vm)
  vm.vm.provision "shell", inline: <<-SHELL
  sudo dnf -y install dnf-plugins-core
  sudo dnf config-manager --add-repo https://download.docker.com/linux/rhel/docker-ce.repo
  sudo dnf install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
  sudo systemctl enable --now docker
  SHELL
end
