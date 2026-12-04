FROM ubuntu:22.04

ENV DEBIAN_FRONTEND=noninteractive

RUN apt-get update && \
    apt-get install -y curl ca-certificates && \
    curl -sL https://deb.nodesource.com/setup_16.x | bash - && \
    apt-get install -y nodejs && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /usr/src/app 

COPY package*.json ./ 
RUN npm install 

COPY . . 
RUN npm run build 

RUN npm install -g serve 

EXPOSE 5001 

CMD ["serve", "-s", "-l", "5001", "build"]
