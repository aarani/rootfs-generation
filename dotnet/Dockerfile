FROM mcr.microsoft.com/dotnet/aspnet:9.0

RUN apt update && apt install socat --yes

COPY ./test/bin/poweroff /bin/poweroff
COPY ./test/sbin/init /sbin/init
COPY ./test/sbin/overlay-init /sbin/overlay-init
COPY ./test/etc/inittab /etc/inittab

RUN mkdir -p /overlay/root /overlay/work /rom