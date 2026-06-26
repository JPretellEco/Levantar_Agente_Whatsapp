___
<h1>  Stack requisito para seguir esta guia </h1>
- Docker 
- Evolution api
- n8n 

# 1. CREAR PROYECTO

~~~ bash
mkdir -p /opt/evolution # Creas la carpeta
cd /opt/evolution # Ingresas a la carpeta
~~~ 

# 2. CREAR `.env`

~~~ bash
nano .env 
sudo nano .env # En caso te aparezca denied 
~~~ 

Una vez ingresado al .env pega esto : 

~~~env
# =========================
# EVOLUTION API
# =========================

SERVER_TYPE=http
SERVER_PORT=8080

# ⚠️ IMPORTANTE: debe ser el puerto REAL expuesto
SERVER_URL=http://evolution_api:8080

AUTHENTICATION_API_KEY=evolution_api_guia

CONFIG_SESSION_PHONE_CLIENT=Evolution API
CONFIG_SESSION_PHONE_NAME=Chrome

CONFIG_SESSION_PHONE_VERSION=2.3000.1032570570

QRCODE_LIMIT=30

WEBSOCKET_ENABLED=true
WEBSOCKET_GLOBAL_EVENTS=true

LANGUAGE=es

# =========================
# POSTGRESQL
# =========================

DATABASE_ENABLED=true
DATABASE_PROVIDER=postgresql
DATABASE_CONNECTION_URI=postgresql://evolution_user:evolution_password@postgres:5432/evolution
DATABASE_CONNECTION_CLIENT_NAME=evolution_api

DATABASE_SAVE_DATA_INSTANCE=true
DATABASE_SAVE_DATA_NEW_MESSAGE=true
DATABASE_SAVE_MESSAGE_UPDATE=true
DATABASE_SAVE_DATA_CONTACTS=true
DATABASE_SAVE_DATA_CHATS=true
DATABASE_SAVE_DATA_LABELS=true
DATABASE_SAVE_DATA_HISTORIC=true

# =========================
# REDIS
# =========================

CACHE_REDIS_ENABLED=true
CACHE_REDIS_URI=redis://redis:6379
CACHE_REDIS_PREFIX_KEY=evolution
CACHE_REDIS_SAVE_INSTANCES=false
CACHE_LOCAL_ENABLED=false
~~~

Para cerrar el .env presiona ctrl + O , ENTER , ctrl + X (debe ser secuencial)

# 3. CREAR `docker-compose.yml`

~~~bash
nano docker-compose.yml 
sudo nano docker-compose.yml # Si sale denied o no puedas escribir dentro
~~~

Una vez dentro 

~~~ YAML
services:

  evolution_api:
    container_name: evolution_api
    image: evoapicloud/evolution-api:latest
    restart: always

    ports:
      - "8080:8080"   # 🔥 CORREGIDO (antes 3100:8080)

    env_file:
      - .env

    volumes:
      - evolution_instances:/evolution/instances

    depends_on:
      - postgres
      - redis

    networks:
      - evolution

  postgres:
    container_name: evolution_postgres
    image: postgres:14
    restart: always

    environment:
      POSTGRES_USER: evolution_user
      POSTGRES_PASSWORD: evolution_password
      POSTGRES_DB: evolution

    volumes:
      - postgres_data:/var/lib/postgresql/data

    networks:
      - evolution

  redis:
    container_name: evolution_redis
    image: redis:latest
    restart: always

    volumes:
      - redis_data:/data

    networks:
      - evolution

volumes:
  evolution_instances:
  postgres_data:
  redis_data:

networks:
  evolution:
    driver: bridge
~~~

Para cerrar el docker-compose.yml presiona ctrl + O , ENTER , ctrl + X (debe ser secuencial)

# 4. LEVANTAR DOCKER

~~~bash
docker compose up -d
~~~


# 5. Descargar n8n desde Docker Desktop

![[Pasted image 20260625232301.png]]

Le damos Pull 
![[Pasted image 20260625232326.png]]

Llamas al contenedor como gustes (ejemplo : n8n)

![[Pasted image 20260625232804.png]]

# 6. VERIFICAS LOS CONTENEDORES

~~~bash
docker ps 
~~~

<img width="1422" height="633" alt="image" src="https://github.com/user-attachments/assets/2c07c0fe-7d8b-401b-9680-973afa26cb1a" />
