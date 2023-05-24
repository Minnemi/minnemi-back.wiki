## Como clonar e inicializar uma cópia da aplicação
Antes de começar, verifique se você tem o [Docker](https://www.docker.com/) instalado e configurado no seu computador.

#### Siga as seguintes etapas:
1. Faça um "fork" do repositório [Minnemi Backend](https://github.com/Minnemi/minnemi-back);
2. Faça um clone do repositório em uma pasta do seu computador;
```
git clone https://github.com/{{seu-username}}/minnemi-back.git)
```
3. Acesse a pasta com o clone da aplicação;
```
cd ./minnemi-back
```
4. Crie um arquivo `.env` com base no `.env.example` disponível, você pode usar o seguinte comando para criar uma cópia:
```
cp .env.example .env
```
5. Agora precisamos iniciar o Docker que realizará todas as instalações necessarias:
```
docker build -t minnemi .
docker run minnemi
```
6. Verifique no navegador se a aplicação está rodando na porta local `80` através do link;
```
http://localhost:80/
```

## Como resolver uma issue
1. No repositório da aplicação, crie uma issue para sua modificação;
2. Discuta com os mantenedores para verificar se realmente é algo pertinente ao projeto;
3. Crie uma nova branch para a sua modificação a partir da branch principal;
```
git checkout -b [nome-da-branch]
```
4. Realize suas modificações no código;
5. No seu repositório, realize uma sincronização com a branch principal da Minnemi Backend;

<p>
  <img width="300px" src="https://github.com/Minnemi/minnemi-back/assets/48590313/342d1b77-f79c-4c36-8fc7-9192343c14c3">
  <img width="300px" src="https://github.com/Minnemi/minnemi-back/assets/48590313/31e13b8a-ffa9-4dee-ba9f-2f787ecdc4d6">
</p>

6. Agora atualize sua branch com a branch principal do repositório:
```
git pull origin develop
```
7. Resolva os conflitos no código;
8. Adicione as modificações na staged área para que você possa realizar o commit;
```
git add [caminho-dos-arquivos-modificados]
```
9. Realize o commit nas modificações seguindo nosso padrão, confira [commit patterns](https://dev.to/renatoadorno/padroes-de-commits-commit-patterns-41co)
```
git commit -m [descre-sua-modificação]
```
10. Realize o push das atualizações para o seu repositório;
```
git push origin [nome-da-branch=atual]
```
11. Crie um pull-request dessa branch para a branch principal;
12. Revise e aprove sua pull-request;
13. Crie uma nova pull-request da sua branch principal para a branch develop da Minnemi Backend;
14. Aguarde o retorno de um mantenedor.
