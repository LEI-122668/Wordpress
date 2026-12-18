<div align="center">

# WordPress com Docker

Um site WordPress com um CV, a correr em três contentores Docker.<br>
Ficha 6 de Engenharia de Software · ISCTE-IUL · 2026/2027

<br>

<img src="docs/cv-claro.png#gh-light-mode-only" alt="Página do CV no WordPress" width="760">
<img src="docs/cv-escuro.png#gh-dark-mode-only" alt="Página do CV no WordPress (modo escuro)" width="760">

<sub>O CV tem modo escuro e um botão para o descarregar em PDF.</sub>

</div>

<br>

## Acessos

| | Endereço | Utilizador | Password |
|:--|:--|:--|:--|
| **Site** | http://localhost | | |
| **Administração** | http://localhost/wp-admin | `Beatriz` | `rALeD*7RaksYBv(Znz` |
| **phpMyAdmin** | http://localhost:8081 | `root` | `MYSQL_ROOT_PASSWORD` do `.env` |

<br>

## Pôr a correr

Só é preciso ter o [Docker Desktop](https://www.docker.com/products/docker-desktop/) instalado.

```bash
git clone https://github.com/LEI-122668/WordPress.git
cd WordPress
copy .env.example .env      # em Linux ou macOS: cp .env.example .env
docker compose up -d
```

O MySQL demora uns segundos a arrancar e os outros dois contentores esperam por ele.
Quando o `docker ps` mostrar o `db` como **healthy**, já se pode abrir http://localhost.

Da primeira vez que a base de dados é criada, o MySQL importa sozinho o `db/backup.sql`,
por isso o site aparece logo com o CV.

<br>

<div align="center">
<sub>Os dados do CV são fictícios.</sub>
</div>
