Vagrant.configure("2") do |config|

  # Перша віртуальна машина: Ubuntu 20.04
  config.vm.define "web-ubuntu" do |ubuntu|
    ubuntu.vm.box = "ubuntu/focal64"
    ubuntu.vm.hostname = "ubuntu-server"
    ubuntu.vm.network "private_network", ip: "192.168.56.10"
    ubuntu.vm.provider "vmware_desktop" do |v|
      v.vmx["memsize"] = "2048"
      v.vmx["numvcpus"] = "2"
    end
  end

  # Друга віртуальна машина: Rocky Linux 9
  config.vm.define "app-rocky" do |rocky|
    rocky.vm.box = "rockylinux/9"
    rocky.vm.hostname = "rocky-server"
    rocky.vm.network "private_network", ip: "192.168.56.11"
    rocky.vm.provider "vmware_desktop" do |v|
      v.vmx["memsize"] = "1024"
      v.vmx["numvcpus"] = "1"
    end
  end

end
