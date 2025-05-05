
## Níveis, Tipos e Técnicas

<img src="https://github.com/user-attachments/assets/0b4c76e1-20be-451c-8b76-81173973a770" width="300px">

>  Para cada momento do ciclo de vida de um determinado produto de software, deve-se utilizar diferentes abordagens, o que inclui técnicas, ferramentas e pessoas

---

## 🔍 Quais são os principais tipos de teste de software?

A depender do contexto e da preferência do profissional ou da empresa, há diversos tipos de testes de software a serem executados:

- **Teste da Caixa Branca** – Avalia a **estrutura interna** do código-fonte, por meio de caminhos de execução específicos, garantindo que todas as instruções sejam cobertas.
- **Teste da Caixa Preta** – Examina o sistema com foco nas **entradas e saídas**, desconsiderando sua estrutura interna. Baseado em requisitos e funcionalidades.
- **Teste da Caixa Cinza** – Combina elementos dos dois anteriores: tem algum conhecimento interno, mas foca também no comportamento externo do sistema.
- **Teste de Regressão** – Garante que mudanças recentes não tenham afetado funcionalidades já existentes. Altamente indicado para automação.
- **Teste de Unidade** – Valida partes isoladas do código (ex: funções, métodos) de forma individual.
- **Teste de Integração** – Verifica se os módulos do sistema se comunicam corretamente entre si.
- **Teste de Carga** – Avalia o desempenho sob alto volume de usuários ou dados.
- **Teste de Usabilidade** – Foca na experiência e facilidade de uso do sistema para o usuário final.
- **Teste de Estresse** – Leva o sistema a **condições extremas** para verificar sua estabilidade e capacidade de recuperação.

---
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

---
