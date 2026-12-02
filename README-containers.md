\# Conteneurisation Juice Shop (Podman + GHCR)



\## Lancer l'application

podman pull ghcr.io/soufianekhalil/juice-shop:latest

podman run -d --name juice-shop -p 3000:3000 ghcr.io/soufianekhalil/juice-shop:latest



Ouvrir http://localhost:3000



\## Build local

podman build -t juice-shop:latest -f Dockerfile .



\## Arrêter

podman stop juice-shop

podman rm juice-shop

