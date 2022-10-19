## Parte 1 - O que monitorar?
 - Quais eventos de negócio?
    * Cadastro de administradores

 - Performance de quais processos?
    * Worker de Importação dos Jogos
    * Websocket das partidas em andamento


## Parte 2 - Como vamos monitorar?
 * Opção 1
   - Erros: Sentry
   - Logs: Papertrail
   - Performance da aplicação: Skylight, Cloudwatch
   
 * Opção 2 
   - Erros: Sentry, Datadog
   - Logs: NewRelic
   - Performance da aplicação: Grafana, Prometheus