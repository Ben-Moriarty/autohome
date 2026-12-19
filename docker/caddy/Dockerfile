FROM caddy:2.11.9
WORKDIR /var
RUN mkdir ./http
COPY ./Caddyfile /etc/caddy/Caddyfile
RUN touch /var/log/caddy.log
