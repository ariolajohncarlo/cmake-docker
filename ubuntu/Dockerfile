FROM ubuntu:24.04

RUN apt-get update

RUN apt-get install -y \
    build-essential=12.10ubuntu1 \
    wget=1.21.4-1ubuntu4.1 \
    libssl-dev=3.0.13-0ubuntu3.6

RUN wget https://cmake.org/files/v3.28/cmake-3.28.3.tar.gz

RUN tar -xvf cmake-3.28.3.tar.gz && \
    cd cmake-3.28.3 && \
    ./bootstrap && \
    make && \
    make install && \
    cd / && \
    rm -rfv /cmake-3.28.3.tar.gz /cmake-3.28.3/

RUN apt-get purge -y wget && \
    apt-get -y autoremove
