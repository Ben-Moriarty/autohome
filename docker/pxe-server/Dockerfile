FROM dockurr/dnsmasq:latest
WORKDIR /var
RUN mkdir ./tftp
ADD https://boot.ipxe.org/x86_64-efi/ipxe.efi /var/tftp/ipxe.efi
