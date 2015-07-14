# NIRA - NeuroMat Individual Report of Activities
## Sobre o NIRA
O NeuroMat Individual Report of Activities (NIRA) possui dois objetivos. Primeiro, ele irá alimentar automaticamente o relatório anual de atividades do projeto, um documento obrigatório que é apresentado anualmente à Fundação de Amparo à Pesquisa do Estado de São Paulo (FAPESP). Segundo, ele servirá como um elo de ligação entre cada investigador e o corpo administrativo do projeto, especialmente na identificação e no tratamento das necessidades para o curso das atividades relacionadas ao projeto.

A versão 0.2 do NIRA contempla os seguintes módulos: autenticação, pessoa, pedidos, atividades do projeto e disseminação. O módulo de autenticação é utilizado para criar os usuários do sistema e o módulo pessoa é utilizado para armazenar dados dos pesquisadores envolvidos no projeto. No módulo de pedidos os pesquisadores podem realizar pedidos de compra de equipamentos e bens de consumo, solicitar reembolsos, diárias, passagens, prestação de serviços e inscrição em eventos. Todos os pedidos realizados no sistema são examinados pelo setor administrativo do projeto. É importante destacar que o sistema apenas recebe os pedidos, cabe a equipe administrativa do projeto definir se eles serão ou não atendidos. O módulo atividades do projeto recebe as informações referente aos eventos, seminários e treinamentos que foram realizadas pelo CEPID. O módulo disseminação armazena as notícias sobre o NeuroMat que foram veiculados em diferentes meios de comunicação, interno ou externo.

Os módulos atividades do projeto e disseminação são utilizados exclusivamente para alimentar o relatório científico. Cada módulo gera uma ou mais tabelas. Essas tabelas podem ser geradas inserindo uma data de inicio e uma data de término, o que permite a geração de relatórios por períodos.      

O NIRA ainda está em desenvolvimento, dúvidas, críticas e sugestões podem ser encaminhadas para o e-mail nira@numec.prp.usp.br.

## Como utilizar o NIRA
O NIRA estabelece três perfis diferentes para o uso do sistema, são eles: Superusuário, Usuário Administrador e Pesquisador. O Superusuário é o usuário que tem acesso a tudo no sistema. Este usuário é o responsável por criar novos usuários. O Usuário Administrador é o responsável por receber, analisar e processar os pedidos que são gerados no sistema. O Pesquisador é o usuário que realiza os pedidos no sistema.

**Uso do NIRA de acordo com o perfil de usuário:**  
* Superusuário
* Usuário Administrador
* [Pesquisador](https://github.com/neuromat/nira/wiki/Pesquisador)

Para utilizar o NIRA é preciso ter um usuário e uma senha. Como nem sempre é possível ter o usuário que requisita o uso do sistema ao lado de um usuário já cadastrado no sistema, o que normalmente acontece é a troca de emails para a solicitação das credenciais de acesso e para o envio de uma senha temporária. Por conta disso, no primeiro acesso de um novo usuário será exibido uma tela (Fig. 1) onde será solicitado a alteração da senha.    

![Tela para troca de senha](http://neuromat.numec.prp.usp.br/relatorio/screenshots/nira/trocar_senha.png)
_Fig. 1 - Tela para realização da troca de senha._

A página inicial do NIRA (Fig. 2) exibe um menu superior com os seguintes links: _Ações recentes_, _idioma_ (Português ou Inglês) e _Bem-vindo(a), Usuário_, que possui os sub-links _Alterar senha_ e _Encerrar sessão_. Abaixo deste menu existe o menu de Administração. Neste menu é possível observar os links _Dados de usuário_ e _Pedidos_. Além disso, no corpo da página inicial foi disponibilizado um botão que quando pressionado exibe todos os pedidos já realizados pelo usuário.

![Página inicial do NIRA](http://neuromat.numec.prp.usp.br/relatorio/screenshots/nira/home.png)
_Fig. 2 - Tela inicial do sistema NIRA_