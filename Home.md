 Wiki – Infra Clásica & DevOps  
**Autor:** Kevin Alcalde  
**Título a obtener:** Administración de Sistemas Linux + Post-títulos DevOps & SRE  

Bienvenido/a a mi cuaderno de bitácora.  
Aquí documento **TODO** lo que hice (y lo que rompí 🙈) para desplegar en mi VPS los servicios **EvolutionAPI ▸ n8n ▸ Portainer** sobre Docker, con túneles SSH y Cloudflare, desde cero hasta producción.

---

## Índice rápido
1. [Objetivo del proyecto](#objetivo)
2. [Arquitectura final](#arquitectura)
3. [Requisitos previos](#requisitos)
4. [Paso a Paso de la instalación](#paso-a-paso)
5. [Automatización & Tunelización](#tuneles)
6. [Problemas encontrados y cómo los resolví](#issues)
7. [Buenas prácticas / “checklist”](#checklist)
8. [Próximos pasos](#roadmap)
9. [Créditos & referencias](#creditos)

---

<a name="objetivo"></a>
## 1. Objetivo del proyecto 🚀
> *“Demostrar competencia en infra clásica (LXD, Docker), añadir práctica DevOps (Portainer, CI/CD) y pinceladas de SRE (monitoring), entregando un stack funcional que exponga una API WhatsApp (EvolutionAPI), un orquestador de flujos (n8n) y su gestor gráfico (Portainer).”*

---

<a name="arquitectura"></a>
## 2. Arquitectura final 🗺️

```mermaid
flowchart LR
  subgraph VPS(Hetzner / Proxmox LXC)
    direction TB
    ct_bastion["Bastión (CT 103)<br>SSH :22<br>Expuesto 10224"]
    ct_app["CT 100 / Ubuntu<br>Docker host"]
    ct_db["PostgreSQL 15<br>Container"]
  end

  ct_app -->|Docker| portainer[(Portainer CE)]
  ct_app --> n8n[(n8n)]
  ct_app --> evolution[(EvolutionAPI)]
  evolution -->|DB_URL| ct_db

  subgraph Túneles
    local["Laptop Kevin<br>127.0.0.1"]
    local -->|ssh -L 50000:10.10.153.4:9000| portainer
    local -->|ssh -L 50001:10.10.153.4:5678| n8n
    local -->|ssh -L 50002:10.10.153.4:8080| evolution
  end
Bastión: contenedor LXC 103 – puentea el puerto 10224 al interior.

CT 100: Ubuntu 22.04 minimal + Docker 24 + docker-compose v2 plugin.

PostgreSQL vive en su propio contenedor para aislar datos.

Portainer/n8n/EvolutionAPI corren en contenedores independientes (fácil debug).

Túneles SSH locales para exponer puertos de forma segura sin exponer nada público.

Cloudflare Tunnel opcional → api.kevin.perfeccion.ar (HTTPS gratis + WAF).

<a name="requisitos"></a>

3. Requisitos previos 📋
Recurso	Versión probada	Notas
Ubuntu 22.04 LTS	5.15.0-107-generic	CT 100 (Proxmox)
Docker Engine	24.0+	Instalado desde repos oficiales
Docker Compose plugin	2.26+	apt install docker-compose-plugin
OpenSSH client	8.9p1	Para túneles -L
Cloudflared	2024-05-14	Opcional, si deseas HTTPS público
PostgreSQL	15-alpine	Contenedor oficial
EvolutionAPI	2.1.1	Imagen atendai/evolution-api
n8n	1.40.0	Imagen n8nio/n8n
Portainer CE	2.20.2	Imagen portainer/portainer-ce

<a name="paso-a-paso"></a>

4. Paso a Paso 🛠️
4.1 Crear volúmenes y red en Docker

docker volume create portainer_data
docker volume create n8n_data
docker volume create evo_store
docker volume create evo_instances
docker network create lab_net
4.2 Archivo docker-compose.yml
yaml
version: "3.9"
networks:
  lab_net:

services:
  portainer:
    image: portainer/portainer-ce:latest
    container_name: portainer
    restart: always
    networks: [lab_net]
    ports:
      - "9000:9000"   # UI
    volumes:
      - /var/run/docker.sock:/var/run/docker.sock
      - portainer_data:/data

  n8n:
    image: n8nio/n8n:latest
    container_name: n8n
    restart: always
    networks: [lab_net]
    ports:
      - "5678:5678"
    environment:
      - N8N_BASIC_AUTH_ACTIVE=true
      - N8N_BASIC_AUTH_USER=${N8N_USER}
      - N8N_BASIC_AUTH_PASSWORD=${N8N_PASS}
    volumes:
      - n8n_data:/home/node/.n8n

  evolution-api:
    image: atendai/evolution-api:latest
    container_name: evolution_api
    restart: on-failure
    networks: [lab_net]
    ports:
      - "8080:8080"
    env_file:
      - .env
    depends_on:
      - postgres
    volumes:
      - evo_store:/evolution/store
      - evo_instances:/evolution/instances

  postgres:
    image: postgres:15-alpine
    container_name: postgres_db
    networks: [lab_net]
    environment:
      POSTGRES_DB: evolution
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: ${PG_PASS}
    volumes:
      - pgdata:/var/lib/postgresql/data

volumes:
  portainer_data:
  n8n_data:
  evo_store:
  evo_instances:
  pgdata:
4.3 Archivo .env (NO subirlo público)

# EvolutionAPI
AUTHENTICATION_API_KEY=AIzaSy...   # generada via openssl rand -hex 32
DATABASE_URL=postgresql://postgres:${PG_PASS}@postgres_db:5432/evolution
# n8n auth
N8N_USER=admin
N8N_PASS=SúperSecreta123#
# PostgreSQL
PG_PASS=Postgres321!
4.4 Levantar el stack

docker compose pull
docker compose up -d          # todo en segundo plano
docker compose ps             # confirmar estado
<a name="tuneles"></a>

5. Automatización & Túneles 🔐
5.1 Script de túnel persistente (tunnel.sh)
#!/bin/bash
while true; do
  echo "[+] Abriendo túnel Portainer:n8n:Evolution..."
  ssh kevin@bunker4.perfeccion.ar -N -p 10224 \
    -L 50000:10.10.153.4:9000  \
    -L 50001:10.10.153.4:5678  \
    -L 50002:10.10.153.4:8080  \
    -o ExitOnForwardFailure=yes
  echo "[!] Túnel caído, reintentando en 5 s..."
  sleep 5
done
Ejecutar en PowerShell (Windows) o Bash (Linux) según corresponda.

5.2 Acceso
Servicio	URL local	URL externa (Cloudflare)
Portainer	http://localhost:50000	https://portainer.kevin.perfeccion.ar
n8n	http://localhost:50001	https://n8n.kevin.perfeccion.ar
EvolutionAPI	http://localhost:50002	https://api.kevin.perfeccion.ar

<a name="issues"></a>

6. Problemas & soluciones 🐞
Nº	Problema	Síntoma	Solución aplicada
1	Docker Compose v1 deprecado	docker-compose up -d unknown shorthand flag -d	Instalé plugin docker-compose-plugin (apt install docker-compose-plugin).
2	Container EvolutionAPI se reinicia	Error: P1000 Authentication failed en logs	Variables POSTGRES_USER/PASSWORD mal. Ajusté .env y recreé stack.
3	ngrok sólo 1 túnel free	Necesitaba 3 puertos	Cambio a túneles SSH + Cloudflare Tunnel.
4	Port 8080 ya usado	EvolutionAPI colisionaba con otro servicio	Eliminé antiguo container (docker stop && rm) y re-exposé 8080.
5	snap no disponible	cannot mount squashfs en CT	Instalé cloudflared vía paquete .deb manual.
6	Bash-it no me gustó	Prompt muy cargado	Desinstalé ~/.bash_it, comenté en .bashrc.
7	Logs en loop	Prisma migrations repetidas	Añadí depends_on + variable DATABASE_URL.

<a name="checklist"></a>

7. Checklist de buenas prácticas ✅
 Volúmenes persistentes fuera del contenedor.

 Variables secretas en .env, no commiteadas.

 Port forwarding restringido a 127.0.0.1.

 Firewall UFW allow sólo 22, 80, 443 (Cloudflare IP ranges).

 TLS gratis vía Cloudflare.

 Portainer RBAC (admin + readonly).

 Script backup.sh dump de pg_dumpall diario → ~/backups.

<a name="roadmap"></a>

8. Próximos pasos 🗓️
GitHub Actions → push de docker-compose.yml triggerea ssh deploy.

Prometheus + Grafana en contenedores para métricas.

Ansible playbook reproducible en cualquier VPS.

Kubernetes: migrar stack a K3s + Traefik 2.

<a name="creditos"></a>

9. Créditos 🙌
Prof. Sergio Alonso & Gero — Guía y bastión bunker4.

Comunidad Bunker4 – feedback y trubleshooting nocturno.

Imágenes Docker oficiales (postgres, n8nio/n8n, portainer/portainer-ce, atendai/evolution-api).

Documentación oficial Docker, Cloudflare, Prisma.

“Si algo falla, que quede escrito.
Si algo funciona, que quede reproducible.” – Kevin Alcalde