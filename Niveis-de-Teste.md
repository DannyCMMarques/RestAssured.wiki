### 🔍 Tipos de Testes de API e seus Níveis

Esses testes geralmente se encaixam no nível de **integração**, mas podem também envolver níveis de **sistema** e **aceitação**, dependendo do objetivo:

| Tipo de Teste           | Objetivo Principal                                            | Nível de Teste         |
|-------------------------|---------------------------------------------------------------|------------------------|
| **Funcional**           | Verificar se a API responde corretamente às entradas válidas  | Integração / Sistema   |
| **Aceitação**           | Garantir que a API atende aos critérios de negócio definidos  | Sistema / Aceitação    |
| **Sanidade**            | Checar rapidamente se a API está funcionando após mudanças    | Sistema                |
| **Contrato**            | Validar a estrutura e o formato da resposta (ex: JSON, Swagger) | Integração            |
| **Saúde dos Endpoints** | Verificar se os endpoints estão acessíveis e estáveis         | Sistema / Produção     |

> 💡 **Observação**: Esses testes não costumam ser unitários, pois envolvem chamadas reais à API.


Esta seção mostra como os níveis de teste se aplicam na prática ao testar APIs com Rest Assured.

| Tipo de Teste         | Objetivo Principal | Exemplo com Rest Assured |
|-----------------------|--------------------|---------------------------|
| **Sanidade / Smoke**  | Verificar se o endpoint está online e responde com sucesso | `then().statusCode(200);` |
| **Funcional**         | Validar se a resposta da API está correta | `.body("mensagem", equalTo("Usuário criado com sucesso"));` |
| **Contrato**          | Checar se o JSON possui a estrutura e tipos esperados | `.body("nome", instanceOf(String.class));` |
| **Aceitação**         | Validar comportamento de negócio esperado | `.body("status", equalTo("aprovado"));` |
| **Erro / Negativo**   | Testar respostas inválidas (404, 400...) | `.statusCode(400).body("erro", containsString("inválido"));` |
| **Autenticação**      | Verificar exigência de token ou header | `.header("Authorization", "Bearer " + token)` |
| **Desempenho**        | Garantir tempo de resposta adequado | `.time(lessThan(2000L));` |
---
