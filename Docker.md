## **DOCKERFILE**
`FROM ubuntu`

`RUN apt-get update`

`RUN apt-get install qtbase5-dev qtchooser qt5-qmake qtbase5-dev-tools -y`

`RUN apt-get install build-essential -y`

`RUN apt-get install -y locales && sed -i -e '/fr_FR.UTF-8 UTF-8/s/^# //' /etc/locale.gen && dpkg-reconfigure --frontend=noninteractive locales && update-locale LANG=fr_FR.UTF-8`

`WORKDIR /root/ RUN mkdir server WORKDIR /root/server/`

`COPY *.pro /root/server/`

`COPY *.cpp /root/server/`

`COPY *.h /root/server/`

`COPY *.db /root/server/`

`RUN qmake /root/server/echoServer.pro`

`RUN make`

`ENTRYPOINT ["./echoServer"]`

##** Команды для запуска контейнера:**
docker build . username/docker-name:version

docker run -it username/docker-name:version -p 33333:33333 -h "127.0.0.1"