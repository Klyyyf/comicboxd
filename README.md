## Como rodar o projeto

Siga as instruções abaixo para configurar e executar o ambiente de desenvolvimento.

### Pré-requisitos

Antes de começar, certifique-se de ter as seguintes ferramentas instaladas em sua máquina:

* [Git](https://git-scm.com)
* [Node.js](https://nodejs.org/en/) (Versão 18 ou superior)
* [Java JDK](https://www.oracle.com/java/technologies/downloads/) (Versão 17 ou 21)

### Rodando o Backend (API)

1. Clone o repositório:
   ```bash
   git clone https://github.com/Klyyyf/comicboxd.git

2. Acesse a pasta do backend:
   ```bash
   cd .\comicboxd-backend\

Antes de rodar o projeto, você precisa configurar as variáveis de ambiente e as chaves de segurança.

3. **Banco de Dados:**
   Crie um banco de dados PostgreSQL com o nome `comicboxd`.
   
4. **Configuração do Properties:**
    Navegue até src/main/resources, duplique o arquivo application.properties.example e renomeie para application.properties.
   
4. Edite o arquivo e coloque a senha do seu banco local em spring.datasource.password.

5. **Gerando as chaves JWT:**
   As chaves que assinam os tokens de login não ficam no repositório. Cada pessoa gera as suas, e elas nunca devem ser commitadas. Na pasta do backend, execute (no Windows, use o Git Bash, que já inclui o OpenSSL):
   ```bash
   openssl genpkey -algorithm RSA -pkeyopt rsa_keygen_bits:2048 -out src/main/resources/app.key
   openssl rsa -in src/main/resources/app.key -pubout -out src/main/resources/app.pub
   ```

6. **Rodando a aplicação:**
    Volte para a raiz do backend e execute:
     ```bash
     ./mvnw spring-boot:run

### Rodando o Frontend (Next.js)

O frontend foi desenvolvido utilizando **Next.js**. Siga os passos abaixo para executá-lo:

6. **Acesse a pasta do projeto web:**
   Abra um terminal na raiz do repositório e entre na pasta do frontend (ajuste o nome da pasta se necessário):
   ```bash
      cd  .\comicboxd-frontend\

7. **Instale as dependências: Execute o comando abaixo para baixar as bibliotecas necessárias:**
   ```bash
      npm install

8. **Execute o projeto: Inicie o servidor de desenvolvimento:**
   ```bash
      npm run dev
9. **Acesse no navegador: O projeto estará rodando no endereço:**
    http://localhost:3000
     

