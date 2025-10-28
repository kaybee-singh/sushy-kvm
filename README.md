# sushy-kvm
Install the required rpms.
```bash
sudo dnf install libvirt-devel pip3
sudo pip3 install sushy-tools
```
Verify that virsh is working and able to list the KVM VMs.
```bash
sudo virsh list --all
```
Create following config file
```bash
sudo tee /etc/sushy-tools.conf <<EOF
SUSHY_EMULATOR_LISTEN_IP = '0.0.0.0'
SUSHY_EMULATOR_LISTEN_PORT = 8000
SUSHY_EMULATOR_LIBVIRT_URI = 'qemu:///system'
SUSHY_EMULATOR_AUTH_FILE = '/etc/sushy-auth.json'
EOF
```
Create following auth file as well.
```bash
sudo tee /etc/sushy-auth.json <<EOF
{
  "admin": "redhat"
}
EOF
```
Run the sushy container
```bash
sudo podman run -d --name sushy-tools \
  --privileged \
  -p 8000:8000 \
  -v /var/run/libvirt:/var/run/libvirt:rw,Z \
  -v /etc/sushy-tools.conf:/etc/sushy-tools.conf:Z \
  -v /etc/sushy-auth.json:/etc/sushy-auth.json:Z \
  quay.io/metal3-io/sushy-tools:latest
```
Check if you are able to access it with curl.
```bash
curl -u admin:redhat http://192.168.122.1:8000/redfish/v1/Systems
```
