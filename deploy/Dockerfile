FROM ubuntu:24.04

RUN apt-get update && apt-get install -y nginx && rm -rf /var/lib/apt/lists/*
RUN rm /etc/nginx/sites-enabled/default
COPY dist/ /var/www/WargaReport/
COPY wargaReport.conf /etc/nginx/sites-available/wargaReport.conf
RUN ln -s /etc/nginx/sites-available/wargaReport.conf /etc/nginx/sites-enabled/wargaReport.conf

CMD ["nginx", "-g", "daemon off;"]