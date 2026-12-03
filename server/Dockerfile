FROM node:16 AS build

ARG NEXUS_AUTH_BASE64

WORKDIR /usr/src/app

COPY . .
COPY package*.json .npmrc ./

RUN (NEXUS_AUTH_BASE64=${NEXUS_AUTH_BASE64} npm ci --no-audit || NEXUS_AUTH_BASE64=${NEXUS_AUTH_BASE64} npm ci --no-audit --maxsockets 1) && rm -f .npmrc

FROM node:16

WORKDIR /usr/src/app

COPY --from=build /usr/src/app ./

EXPOSE 9000

CMD [ "npm", "start" ]
