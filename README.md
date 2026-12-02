# VagaFácil

Guia de vagas compartilhadas do condomínio: o morador informa bloco e apartamento e vê sua vaga, com quem a divide e onde ela fica no mapa 3D do estacionamento.

Uma criação **NoSenSe Creations**.

## Como colocar no ar (GitHub Pages)

1. No GitHub, crie um repositório novo (ex.: `vagafacil`).
2. Clique em **Add file → Upload files** e arraste os arquivos desta pasta: `index.html`, `dados.csv`, `README.md` e `.nojekyll`.
3. Vá em **Settings → Pages**, escolha **Deploy from a branch**, branch `main`, pasta `/ (root)` e salve.
4. Em 1 a 2 minutos o site fica disponível em `https://SEU-USUARIO.github.io/vagafacil/`. Esse é o link para enviar aos moradores.

## Como a síndica atualiza os dados

Os dados oficiais ficam no arquivo `dados.csv`, que todos os moradores veem.

1. Abra o site e vá em **Cadastro**. Cadastre os ocupantes ou cole as linhas de uma planilha.
2. Clique em **Baixar dados.csv**.
3. No GitHub, abra o arquivo `dados.csv`, clique no lápis (editar) ou em **Add file → Upload files**, substitua pelo arquivo baixado e clique em **Commit changes**.
4. Em cerca de 1 minuto, todos os moradores passam a ver a versão nova.

Enquanto o `dados.csv` não for atualizado no GitHub, as mudanças ficam só no navegador de quem cadastrou. O indicador no topo avisa: “Alterações só neste navegador”.

### Formato do dados.csv

Uma linha por apartamento, separada por ponto e vírgula:

```
vaga;bloco;apto;nome;contato;tipo
145;5;302;Ana Ribeiro;11 99999-0000;compartilhada
145;5;401;Carlos Mendes;;compartilhada
88;1;201;Paulo Teixeira;;
```

Dois apartamentos na mesma vaga formam uma vaga compartilhada.

## Privacidade

Num repositório **público**, qualquer pessoa com o link pode ler o `dados.csv`. Combine com o condomínio o que publicar. O mínimo para o guia funcionar é vaga, bloco e apartamento: nome e contato são opcionais.
