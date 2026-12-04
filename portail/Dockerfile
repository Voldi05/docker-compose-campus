# Image du portail du campus : portail-campus:1.0
# Utilisée par les deux conteneurs web-a et web-b.
FROM nginx:1.27.3-alpine

# Configuration du serveur web (ajoute l'en-tête X-Served-By)
COPY default.conf /etc/nginx/conf.d/default.conf

# Page du portail
COPY index.html /usr/share/nginx/html/index.html

EXPOSE 80
