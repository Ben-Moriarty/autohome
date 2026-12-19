FROM dockurr/dnsmasq:2
WORKDIR /var
RUN mkdir ./tftp
ADD https://boot.ipxe.org/x86_64-efi/ipxe.efi /var/tftp/ipxe.efi
COPY ./dnsmasq.conf /etc/dnsmasq.conf
COPY ./proxmox.ipxe /var/tftp
