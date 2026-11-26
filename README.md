# Lyon 2 NoSQL Tutorial

Jupyter notebooks to learn Redis, MongoDB and OrientDB from Python. The setup guide is on the [tutorials site](https://andfanilo.github.io/lyon2/nosql/).

## Prerequisites

- Git
- [uv](https://docs.astral.sh/uv/getting-started/installation/)
- Docker Desktop, with `docker compose` working from the command line

## Run the tutorial

```bash
git clone https://github.com/andfanilo/lyon2-nosql
cd lyon2-nosql
uv sync
docker compose up -d
uv run jupyter lab
```

`docker compose up -d` starts Redis on port 6379, MongoDB on port 27017, and OrientDB on ports 2424 and 2480 in the background. Open the notebooks in `notebooks/` in order.

Stop the databases with `docker compose down`. It deletes their data.

## Import data into MongoDB

The `mongo` container sees the `data` folder as `/data/import`. Run `mongoimport` inside the container:

```bash
docker compose exec mongo mongoimport --db MovieLens --collection movies --file /data/import/movielens_movies.json
```

## Contributions

A huge thanks to Damien SIMONIN FEUGAS for a huge part of those NoSQL tutorials which were translated into Jupyter notebooks !
