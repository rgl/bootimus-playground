# About

My [Bootimus](https://github.com/garybowers/bootimus) playground.

## Usage (Ubuntu Desktop)

Install docker, libvirt, qemu, and terraform.

Create the `br-lan` bridge to access the physical network:

```bash
sudo -i
# review the configuration in the files at /etc/netplan and replace them all
# with a single configuration file:
ls -laF /etc/netplan
upstream_interface='eth0'
upstream_mac="$(ip link show $upstream_interface | perl -ne '/ether ([^ ]+)/ && print $1')"
cat >/etc/netplan/00-config.yaml <<EOF
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    eth0: {}
  bridges:
    br-lan:
      # inherit the MAC address from the enslaved eth0 interface.
      # NB this is required in machines that have intel AMT with shared IP
      #    address to prevent announcing multiple MAC addresses (AMT and OS
      #    eth0) for the same IP address.
      macaddress: $upstream_mac
      parameters:
        # disable STP.
        # NB this prevents a 15-to-30-second network delay every time the
        #    bridge or a virtual machine boots up.
        stp: false
        forward-delay: 0
      #link-local: []
      dhcp4: true
      #dhcp4: false
      #addresses:
      #  - 192.168.1.11/24
      #routes:
      #  - to: default
      #    via: 192.168.1.254
      #nameservers:
      #  addresses:
      #    - 192.168.1.254
      #  search:
      #    - lan
      interfaces:
        - $upstream_interface
EOF
rm -f /etc/netplan/50-cloud-init.yaml
netplan apply
netplan get
nmcli connection show
nmcli connection show netplan-eth0
nmcli connection show netplan-br-lan
nmcli device show
# NB verify that eth0 and br-lan show as unmanaged.
#    they are managed by NetworkManager instead of
#    systemd-networkd.
networkctl list
exit
```

Verify that no other service is using the required ports:

```bash
#     67: BOOTP/DHCP/proxyDHCP server
#   4011: BOOTP/DHCP/proxyDHCP server
#     68: BOOTP/DHCP client
#     69: TFTP server
#    445: SMB server
#  10809: NBD server
#   8080: bootimus http server
#   8081: bootimus admin server
sudo ss -anlp | grep -E ':(67|68|69|445|4011|8080|8081|10809)\s+'
```

If the above returns any result, it means your machine already has running
service that uses any of those ports and you need to, either bind to a specific
network interface, or you need to stop them before starting bootimus. For
example, by using:

```bash
sudo virsh net-destroy default # stop the network.
sudo systemctl stop smbd
```

Execute the bootimus server in foreground:

```bash
# NB the bootimus --windows-smb-port parameter can be used to change the default
#    smb port from 445 to something else, but it can only be accessed from
#    windows 11 24H2 (or later) or windows server 2025 (or later). the port
#    cannot be changed on earlier windows versions.
# see https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-ports?tabs=command-line
# see https://bootimus.com/docs/deployment
# see https://github.com/garybowers/bootimus/releases
# see https://github.com/garybowers/bootimus/blob/v0.1.82/Dockerfile
# see https://hub.docker.com/r/garybowers/bootimus/tags
bootimus_image="garybowers/bootimus:0.1.82"
bootimus_bind_interface="br-lan"
bootimus_host="$(ip -4 addr show $bootimus_bind_interface | perl -ne '/inet ([^ \/]+)/ && print $1')"
bootimus_url="http://${bootimus_host}:8081"
bootimus_api_url="${bootimus_url}/api"
bootimus_boot_url="http://${bootimus_host}:8080"
install -d data
docker run --rm "$bootimus_image" serve --help # show the help.
docker run \
    --rm \
    -it \
    --name bootimus \
    --net host \
    --volume ./data:/data \
    "$bootimus_image" \
        serve \
        --bind-interface "$bootimus_bind_interface" \
        --proxy-dhcp \
        --windows-smb
```

Switch to another shell.

Set the `admin` user password:

```bash
bootimus_admin_password='admin'
docker exec bootimus /bootimus user set-password admin --password "$bootimus_admin_password"
```

Access the Bootimus Admin Panel and login as the `admin` user:

```bash
xdg-open "$bootimus_url"
```

Configure Bootimus:

```bash
bootimus_admin_token="$(curl \
    --silent \
    --show-error \
    -X POST \
    "$bootimus_api_url/login" \
    -H 'Content-Type: application/json' \
    -d "$(jq \
        --null-input \
        --arg u admin \
        --arg p "$bootimus_admin_password" \
        '{username: $u, password: $p}')" \
    | jq -r .data.token)"

bootimus_api_url="$bootimus_api_url" \
bootimus_admin_token="$bootimus_admin_token" \
    ./configure.sh
```

Show the Bootimus generated boot menu:

```bash
curl "$bootimus_boot_url/menu.ipxe"
```

Execute WireShark with one of the following capture filters:

* `ether host 02:00:00:00:00:00`
* `port 67 or port 68 or port 69 or port 8080`

Start a local virtual machine that boots from bootimus:

```bash
terraform init
terraform apply
```

Configure the virtual machine BMC endpoint:

```bash
redfish_host="$(terraform output --json vbmc_addresses | jq -r .[0])"
redfish_port="$(terraform output --json vbmc_ports | jq -r .[0])"
redfish_base_url="https://$redfish_host:$redfish_port"
redfish_system_url="$redfish_base_url$(http --verify no "$redfish_base_url/redfish/v1/Systems" | jq -r '.Members[]."@odata.id"')"
curl -sk -u 'admin:admin' "$redfish_system_url" | jq
bootimus_api_url="$bootimus_api_url" \
bootimus_admin_token="$bootimus_admin_token" \
    ./configure.sh \
        configure-client-bmc \
        '02:00:00:00:00:00' \
        "$redfish_host" \
        "$redfish_port" \
        'admin' \
        'admin'
```

Open the vm0 Client in Bootimus, then control its power.

And when you are ready, destroy everything:

```bash
terraform destroy
docker kill bootimus
sudo rm -rf data tmp
```

# Troubleshoot

Review the articles:

* [Windows Setup: Deployment Troubleshooting and Log Files](https://learn.microsoft.com/en-us/windows-hardware/manufacture/desktop/deployment-troubleshooting-and-log-files?view=windows-11).

Review the commands:

```bash
# inspect bootimus.
docker inspect bootimus | jq
docker exec bootimus ps -efww --forest
docker exec bootimus /bootimus serve --help

# confirm its serving our bootloader.
curl -s http://192.168.8.11:8080/wimboot | sha256sum
sha256sum ipxe/artifacts-amd64/amd64/wimboot

# verify that we can access the bootimus smb share.
docker exec bootimus cat /data/smb/smb.conf
smbclient --no-pass //192.168.8.11/windows-server-2025-amd64 --command 'ls sources/boot.wim'

# show information about the windows-pe boot.wim file.
docker exec bootimus wiminfo /data/isos/windows-pe-amd64/iso/sources/boot.wim
docker exec bootimus wimdir /data/isos/windows-pe-amd64/iso/sources/boot.wim | grep -i netkvm
docker exec bootimus wimdir /data/isos/windows-pe-amd64/iso/sources/boot.wim | grep -i winpeshl.ini
docker exec bootimus wimdir /data/isos/windows-pe-amd64/iso/sources/boot.wim | grep -i startnet.cmd
docker exec bootimus wimextract /data/isos/windows-pe-amd64/iso/sources/boot.wim 1 /Windows/System32/winpeshl.ini --to-stdout
docker exec bootimus wimextract /data/isos/windows-pe-amd64/iso/sources/boot.wim 1 /Windows/System32/startnet.cmd --to-stdout

# show information about the windows-server-2025 boot.wim file.
docker exec bootimus wiminfo /data/isos/windows-server-2025-amd64/iso/sources/boot.wim
docker exec bootimus wimdir /data/isos/windows-server-2025-amd64/iso/sources/boot.wim 2 | grep -i netkvm
docker exec bootimus wimdir /data/isos/windows-server-2025-amd64/iso/sources/boot.wim 2 | grep -i winpeshl.ini
docker exec bootimus wimdir /data/isos/windows-server-2025-amd64/iso/sources/boot.wim 2 | grep -i startnet.cmd
docker exec bootimus wimextract /data/isos/windows-server-2025-amd64/iso/sources/boot.wim 2 /Windows/System32/winpeshl.ini --to-stdout
docker exec bootimus wimextract /data/isos/windows-server-2025-amd64/iso/sources/boot.wim 2 /Windows/System32/startnet.cmd --to-stdout

# show the files differences between the two images inside the windows-server-2025 boot.wim file.
docker exec bootimus wimdir /data/isos/windows-server-2025-amd64/iso/sources/boot.wim 1 >windows-server-2025-amd64-1.txt
docker exec bootimus wimdir /data/isos/windows-server-2025-amd64/iso/sources/boot.wim 2 >windows-server-2025-amd64-2.txt
diff -u windows-server-2025-amd64-1.txt windows-server-2025-amd64-2.txt
rm windows-server-2025-amd64-1.txt windows-server-2025-amd64-2.txt

# show information about the windows-11 boot.wim file.
docker exec bootimus wiminfo /data/isos/windows-11-amd64/iso/sources/boot.wim
docker exec bootimus wimdir /data/isos/windows-11-amd64/iso/sources/boot.wim 2 | grep -i netkvm
docker exec bootimus wimdir /data/isos/windows-11-amd64/iso/sources/boot.wim 2 | grep -i winpeshl.ini
docker exec bootimus wimdir /data/isos/windows-11-amd64/iso/sources/boot.wim 2 | grep -i startnet.cmd
docker exec bootimus wimextract /data/isos/windows-11-amd64/iso/sources/boot.wim 2 /Windows/System32/winpeshl.ini --to-stdout
docker exec bootimus wimextract /data/isos/windows-11-amd64/iso/sources/boot.wim 2 /Windows/System32/startnet.cmd --to-stdout

# show the windows distro profile.
sudo sqlite3 data/bootimus.db ".schema distro_profiles"
sudo sqlite3 data/bootimus.db "select * from distro_profiles where family='windows'"
#sudo sqlite3 data/bootimus.db "select profile_id,kernel_paths,default_boot_params from distro_profiles where family='windows'"
#sudo sqlite3 data/bootimus.db "update distro_profiles set kernel_paths='[]' where profile_id='windows'"

# show the windows images.
sudo sqlite3 data/bootimus.db ".schema images"
sudo sqlite3 data/bootimus.db "select * from images where distro='windows'"
#sudo sqlite3 data/bootimus.db "select name,boot_params from images where name='windows-server-2025-amd64'"
#sudo sqlite3 data/bootimus.db "select name,boot_params from images where name='windows-11-amd64'"
#sudo sqlite3 data/bootimus.db "update images set boot_params='' where name='windows-server-2025-amd64'"
#sudo sqlite3 data/bootimus.db "update images set boot_params='' where name='windows-11-amd64'"

# show the clients.
sudo sqlite3 data/bootimus.db ".schema clients"
sudo sqlite3 data/bootimus.db "select * from clients"
```
