FROM node

WORKDIR /client

COPY package*.json /client/

RUN npm install

COPY . /client/

ENV NODE_OPTIONS=--openssl-legacy-provider

EXPOSE 3000
CMD [ "npm", "start"]