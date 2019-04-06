

> VBoxManage createvm --name $VM --ostype "Ubuntu_64" --register
> VBoxManage createhd --filename /home/bipul/VirtualBox\ VMs/$VM/$VM.vdi --size 10000

> VBoxManage storagectl $VM --name "SATA Controller" --add sata --controller IntelAHCI
> VBoxManage storageattach $VM --storagectl "SATA Controller" --port 0 --device 0 --type hdd --medium /home/bipul/VirtualBox\ VMs/$VM/$VM.vdi
> VBoxManage storagectl $VM --name "IDE Controller" --add ide
> VBoxManage storageattach $VM --storagectl "IDE Controller" --port 0 --device 0 --type dvddrive --medium /home/bipul/Ubuntu.iso
> #Enable IO APIC With IO APIC enabled
> VBoxManage modifyvm $VM --ioapic on
> VBoxManage modifyvm $VM --memory 512 --acpi on --boot1 dvd --nic1 nat

> VBoxManage modifyvm $VM --boot1 dvd --boot2 disk --boot3 none --boot4 none

> #Disable USB. USB2.0, USB3.0 controllers.
> VBoxManage modifyvm $VM --usb off
> VBoxManage modifyvm $VM --usbehci off
> VBoxManage modifyvm $VM --usbxhci off

> #Allocate the vm a specific RAM as well as vram size as shown below;
> VBoxManage modifyvm $VM --memory 1024 --vram 128

> #Assign my VM two NICs, NAT and Bridged for NIC1 and NIC2 respectively.
> VBoxManage modifyvm $VM --nic1 bridged --bridgeadapter1 e1000g0

> sudo ln -s /usr/lib/virtualbox/UnattendedTemplates /usr/share/virtualbox/UnattendedTemplates

> VBoxManage unattended install $VM --iso=/home/bipul/Ubuntu.iso --user=$VM  --full-user-name=$VM1 --password=asdert --install-additions --time-zone=UTC --country=IN --hostname=$VM.example.com --start-vm=gui

