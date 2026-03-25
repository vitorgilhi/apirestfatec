Projeto Back end em nodejs

criou readme.md

iniciou controle de versão via git

```bash
git init
```

para os alunos que o git init iniciou na branch "master"        
```bash
git checkout -b main
``

```bash
git commit -m "primeiro commit"
```

``` para ver as alterações pendentes
git status
```

padrão que será utilizado de import foi alterado de 
common.js para module
Alteração feita no package.json, codigo abaixo:
```js
  "type":"module",
```
foi criado um script para inicialização do projeto, com o nome de `dev`, script abaixo como exemplo:
```js
    "dev":"node -- watch ./src/server.js"
```

como iniciar o projeto, acesse o terminal e execute o comando:
```bash
npm run dev
```

banco de dados utilizado no projeto: `mysql`
dependencia utilizda: `mysql2`
```bash
npm install mysql2
```