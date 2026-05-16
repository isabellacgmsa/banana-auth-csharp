# Back-end Autenticação - Banana Ltda

Este microsserviço é responsável exclusivo pela gestão de usuários (cadastro e login) e pela emissão de tokens JWT para o ecossistema da aplicação.

## Tecnologias e Justificativas

* **C# com ASP.NET Core Web API:** Escolhido por sua robustez, performance e forte tipagem, ideal para microsserviços de segurança.
* **Entity Framework Core (EF Core):** ORM padrão do ecossistema .NET, agiliza a comunicação com o banco de dados e previne vulnerabilidades como SQL Injection.
* **SQLite:** Banco de dados relacional escolhido para facilitar a avaliação do teste, pois não exige a instalação de um servidor de banco de dados na máquina do avaliador.
* **BCrypt.Net-Next:** Biblioteca padrão da indústria para realizar o hash seguro das senhas dos usuários antes de salvá-las no banco.

## Variáveis de Ambiente e Configuração

A chave de assinatura do JWT deve ser compartilhada entre os serviços. Neste ambiente de desenvolvimento, ela está configurada no `appsettings.json`:

\`\`\`json
"Jwt": {
  "Secret": "SuperChaveSecretaBananaLtda2026!@#"
}
\`\`\`
*(Nota: Em um ambiente de produção real, este valor seria injetado via variáveis de ambiente do sistema operacional ou gerenciador de secrets).*

## Funcionalidades e Diferenciais (Bônus)

* **Refresh Token (Funcionalidade Bônus):** Implementação de um fluxo seguro de renovação de sessão. O JWT de acesso possui uma vida curta (15 minutos) para mitigar riscos de interceptação, enquanto um Refresh Token opaco e com maior validade (7 dias) é armazenado no banco de dados para emitir novos JWTs silenciosamente, melhorando drasticamente a experiência do usuário.
* **Criptografia de Senha:** Utilização da biblioteca `BCrypt.Net-Next` para garantir que as senhas sejam "salgadas" (salted) e com hash unidirecional antes da persistência no banco.
* **CORS Configurado:** Políticas de Cross-Origin Resource Sharing ajustadas para comunicação fluida com o Front-end React.
* **Documentação Viva:** Swagger/OpenAPI integrado nativamente para testes rápidos de endpoints.

## Como rodar o projeto localmente

1. Certifique-se de ter o **.NET SDK** instalado (versão 6 ou superior).
2. Clone o repositório e abra o terminal na pasta raiz do projeto.
3. Restaure as dependências e crie o banco de dados executando:
   \`\`\`bash
   dotnet ef database update
   \`\`\`
4. Inicie o servidor:
   \`\`\`bash
   dotnet run
   \`\`\`
5. A API estará disponível e a documentação pode ser acessada adicionando `/swagger` na URL gerada pelo terminal.