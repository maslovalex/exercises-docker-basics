FROM ubuntu:24.04

EXPOSE 5001

RUN apt-get update -y && apt-get install -y curl

RUN curl -sL https://deb.nodesource.com/setup_16.x | bash
RUN apt-get install -y nodejs

WORKDIR /usr/src/app

COPY --parents package*.json public src ./

RUN npm install
RUN npm run build
RUN npm install -g serve

CMD ["serve", "-s", "-l", "5001", "build" ]
