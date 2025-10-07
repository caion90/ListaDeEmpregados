FROM node:18-alpine as build

WORKDIR /app



# Copy package.json (and package-lock.json if present) and install dependencies
COPY package.json ./
COPY package-lock.json* ./
RUN npm install

#teste

COPY . ./

# Allow passing the API base URL at build time (also falls back to a default)
ARG REACT_APP_API_BASE_URL=44.203.53.43
ENV REACT_APP_API_BASE_URL=${REACT_APP_API_BASE_URL}

RUN npm run build

## stage 2
FROM nginx:1.17.0-alpine

COPY --from=build /app/build /var/www

COPY nginx.conf /etc/nginx/nginx.conf

RUN ln -sf /dev/stdout /var/log/nginx/access.log 
RUN ln -sf /dev/stderr /var/log/nginx/error.log

EXPOSE 80

ENTRYPOINT ["nginx","-g","daemon off;"]
