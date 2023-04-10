# Local setup
Tested with Python version 3.9 and beyond.

`pip install -r requirements.txt`

Local development should be managed via simply running main.py, however, you can also run a gunicorn server with it as a production WSGI server.

# Docker Deployment 

Use the given Dockerfile to set up the app image. 

```# Base image. Change the image as you see fit
FROM python:3.9

# Set working directory
WORKDIR /app

COPY . .

RUN pip install -r requirements.txt

EXPOSE 8000

# Set environment variables
ENV FLASK_APP=main.py
ENV FLASK_ENV=production
ENV MONGO_URI=/app/mongo_uri.txt

CMD ["gunicorn", "-w", "4", "-b", "0.0.0.0:8000", "main:app"]
```

Be sure to set up and configure your nginx server as well for this.

```
FROM nginx:1.15.8

RUN rm /etc/nginx/nginx.conf
COPY nginx.conf /etc/nginx/
RUN rm /etc/nginx/conf.d/default.conf
COPY project.conf /etc/nginx/conf.d/
COPY static /app/static # Not good practice and should use a volume instead.

RUN mkdir /etc/nginx/ssl
RUN mkdir /etc/nginx/ssl/certs
RUN mkdir /etc/nginx/ssl/private



COPY www.myfqdn.com-ca.pem /etc/nginx/ssl/certs/www.myfqdn.com-ca.pem
```

Then use the following docker-compose file to compose your app

```
version: "3"

volumes:
  static:
services:
  app:
    container_name: sailorsdailyjill
    restart: always
    build:
      context: .
      dockerfile: Dockerfile
    command: gunicorn -w 1 -b 0.0.0.0:8000 main:app
    ports:
      - "8000:8000"
    volumes:
      - .:/app
    environment:
      MONGO_URI: #Use a more secure method than a plaintext uri
      FLASK_APP: main.py
      FLASK_DEBUG: production
    networks:
      sailorsdailyjill:
        ipv4_address: 172.18.0.2

  nginx:
    container_name: sailorsdailyjill-nginx
    restart: always
    build:
      context: ./nginx
      dockerfile: Dockerfile
    volumes:
      - static:/app/static
    ports:
      - "80:80"
      - "443:443"
    depends_on:
      - app
    networks:
      sailorsdailyjill:
        ipv4_address: 172.18.0.3 #Configure this however you want.
networks:
  sailorsdailyjill:
    driver: bridge
    ipam:
      config:
        - subnet: 172.18.0.0/16 
```
And create the container by using:
`docker-compose up`