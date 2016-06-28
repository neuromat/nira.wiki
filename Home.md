# NIRA - NeuroMat Individual Report of Activities
## Sobre o NIRA
O NeuroMat Individual Report of Activities (NIRA) é um sistema que pode ser utilizado pelos [Centros de Pesquisa, Inovação e Difusão](http://cepid.fapesp.br/home/) (Cepids) apoiados pela [Fundação de Amparo à Pesquisa do Estado de São Paulo](http://www.fapesp.br/) (FAPESP). Seu objetivo é auxiliar na elaboração do relatório anual de atividades, um documento obrigatório que é apresentado anualmente à FAPESP.

O NIRA é um software de código aberto, licenciado sob os termos da [Mozilla Public License Version 2.0](https://www.mozilla.org/en-US/MPL/2.0/). Seu código foi desenvolvido utilizando o framework [Django](https://www.djangoproject.com/), que é baseado na linguagem [Python](https://www.python.org/). O NIRA utiliza em sua interface o layout padrão do Django, mas também pode fazer uso de um pacote chamado [Django Suit](http://djangosuit.com/). O Django Suit, contudo, está licenciado sob os termos da [Creative Commons Attribution-NonCommercial 3.0](https://creativecommons.org/licenses/by-nc/3.0/br/), o que significa que seu uso é gratuito apenas para fins não comerciais.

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