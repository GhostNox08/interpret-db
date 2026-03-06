# interpret-db

Para subir os containeres dos bancos de dados Redis e PostgreSQL, é necessário ter o Docker e o docker-compose instalados

É recomendado a utilização do Linux (seja nativamente ou via WSL).

---

1. Navegue até a raíz do repositório (onde está o arquivo **docker-compose.yaml**)

2. Crie um arquivo chamado **.env**, copie o conteúdo de **.env.example** e preencha as variáveis indicadas (não deixe espaço entre o = e o valor da variável).

3. Execute o comando:

```
docker compose up -d
```

---

Para verificar o estado dos containeres, execute:

```
docker ps
```
