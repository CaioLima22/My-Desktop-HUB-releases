# Política de Privacidade — My Desktop Hub

_Última atualização: 5 de dezembro de 2026_

O **My Desktop Hub** é um aplicativo para Windows que roda inteiramente no seu computador. Ele não tem servidor próprio: não existe nenhum serviço nosso recebendo, guardando ou processando os seus dados.

## Quais dados o app acessa

Quando você conecta sua conta Google, o app pede apenas permissões **somente leitura**:

| Escopo | Para quê |
| --- | --- |
| `openid`, `email` | Mostrar qual conta Google está conectada. |
| `https://www.googleapis.com/auth/gmail.readonly` | Listar e exibir seus e-mails dentro do app. |
| `https://www.googleapis.com/auth/calendar.calendarlist.readonly` | Listar suas agendas. |
| `https://www.googleapis.com/auth/calendar.events.readonly` | Exibir seus eventos dentro do app. |

O app não envia, apaga, altera nem marca e-mails ou eventos. Esses dados são usados só para mostrar as informações a você dentro do próprio app.

## Onde os dados ficam

- Os dados sincronizados (como e-mails e eventos) ficam só no seu computador, num banco de dados local (SQLite).
- Os tokens de acesso e as credenciais ficam no **Gerenciador de Credenciais do Windows**.
- A comunicação acontece diretamente entre o seu computador e as APIs do Google, por HTTPS.

## Compartilhamento

Nenhum dado é vendido, compartilhado, transferido nem enviado a terceiros. O app não usa seus dados para publicidade, não os usa para treinar modelos de IA e não tem análise de uso nem telemetria.

## Política de dados do Google

O uso e a transferência de informações recebidas das APIs do Google seguem a [Política de Dados do Usuário dos Serviços de API do Google](https://developers.google.com/terms/api-services-user-data-policy), incluindo os requisitos de **Uso Limitado** (Limited Use).

## Como revogar o acesso e apagar os dados

- No app: **Configurações > Conta Google > Desconectar**. Isso revoga o acesso no Google e remove os tokens do Gerenciador de Credenciais. Na mesma tela você pode escolher apagar também os e-mails guardados no computador.
- Na sua conta Google: acesse [myaccount.google.com/permissions](https://myaccount.google.com/permissions) e remova o acesso do My Desktop Hub.

## Alterações

Se esta política mudar, a nova versão será publicada neste arquivo, com a data atualizada.

## Contato

Dúvidas ou pedidos: abra uma [issue neste repositório](https://github.com/CaioLima22/My-Desktop-HUB-releases/issues).
