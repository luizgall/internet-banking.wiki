**A**s rotas estão divididas nas ações que o usuário pode fazer na aplicação. Portanto, temos as rotas:
* `/login` => que é a tela de login, página inicial para quem não está logado (ou melhor, unica pagina acessível pra quem não está logado)
* `/` => dashboard, que é o ambiente do usuário logado
* `/extratos` => tela com exibição dos extratos do usuário
* `/transferencia` => tela para realizar uma transferencia

Com isso, a gente modularizou a aplicação baseado nas rotas para que, quando o user chama uma rota, não precise carregar os arquivos de outra rota, somente da sendo requisitada. Assim, todos os arquivos referentes a uma rota estão no caminho `src/app/components/nome_da_rota`

Por exemplo, na rota `/transferencia`, dentro da pasta `src/app/components/transferencia` a gente tem os arquivos:

* `transferencia.component.html` (template do componente transferencia)
* `transferencia.component.scss` (estilos do componente transferencia)
* `transferencia.component.spec.ts` (teste do typescript do componente transferencia)
* `transferencia.component.ts` (typescript do componente transferencia)
* `transferencia.service.spec.ts` (teste do serviço transferencia)
* `transferencia.service.ts` (typescript do serviço transferencia)

Os outros COMPONENTES que não são relacionados diretamente a uma rota também têm uma pasta com seus arquivos dentro de "components" e os SERVIÇOS que não estão diretamente relacionados a uma rota se encontram em `src/app/services` com `src/app/nome_do_servico.service.ts` e `src/app/nome_do_servico.service.spec.ts`