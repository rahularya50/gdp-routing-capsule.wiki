# Notes when setting up AWS:
- Add IPv6 to the VPC, subnet, etc
- We use `c5n.large` instance types

# Instance setup
- Make sure the instance is part of the same cluster
- Create a second Network Interface in the same subnet with an IPv6 address
- Add this Network Interface to the EC2 instance (as eth1)
- Ensure that our (one) Elastic IP is associated with the EC2 instance you wish to ssh into. If you want to access another instance, either move the IP to that instance, or start both instances, ssh into the one with the public IP, and then ssh into the other using its private IP (TODO: get IPv6 working?)
- Start the machine, and run
```
ssh ec2-user@gdp.rahularya.org
```
- Install things using
```
sudo -i yum install -y git gcc openssl-devel kernel-devel-$(uname -r) bc numactl-devel make net-tools vim pciutils iproute wget python2 git
sudo alternatives --set python /usr/bin/python2
```
- Clone repo into folder using
```
git clone https://github.com/rahularya50/gdp-routing-capsule.git gdp
```
- Start docker with
```
sudo amazon-linux-extras install docker
sudo systemctl start docker
sudo usermod -a -G docker ec2-user
```
Log out and back in at this step.
- Set up DPDK drivers using
```
sudo modprobe uio
sudo modprobe uio_pci_generic
git clone git://dpdk.org/dpdk-kmods
cd dpdk-kmods/linux/igb_uio
make
sudo insmod igb_uio.ko
cd ~
```
- Run `ethtool -i eth1` to get PCI address of eth1 (probably `0000:00:06.0`)
- Use DPDK driver for this network device by running
```
docker run --rm --privileged --network=host \
    -v /lib/modules:/lib/modules \
    getcapsule/dpdk-devbind:19.11.6 \
    /bin/bash -c 'dpdk-devbind.py --force -b igb_uio #PCI_ADDR#'
```
replacing `#PCI_ADDR#` with the PCI address we just found
- We enable HugePages using
```
sudo su
echo "vm.nr_hugepages = 2048" >> /etc/sysctl.conf
sysctl -e -p
exit
```
- Go into the docker container using
```
docker run -it --rm     --privileged     --network=host     --name sandbox     --cap-add=SYS_PTRACE     --security-opt seccomp=unconfined     -v /lib/modules:/lib/modules     -v /dev/hugepages:/dev/hugepages     -v /home/ec2-user/gdp:/gdp     -v/usr/local/cargo/registry:/usr/local/cargo/registry     getcapsule/sandbox:19.11.6-1.50 /bin/bash
```
- Go into the `gdp` folder and run `rustup default nightly`
- Run `cargo run -- -f conf.toml` to start the switch!