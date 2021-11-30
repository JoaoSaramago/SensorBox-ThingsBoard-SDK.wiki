# Manual de utilização da plataforma ThingsBoard e da biblioteca SensorBox-ThingsBoard-SDK

Este manual é principalmente direcionado a alunos do Instituto Superior Técnico (IST) que pretendam usar a plataforma de IoT ThingsBoard "Community Edition" em conjunto com a biblioteca aqui criada. Neste é possível encontrar casos de uso do sistema e a sua explicação.

As versões das principais dependências deste manual são:
- [Plataforma de IoT ThingsBoard](https://github.com/thingsboard/thingsboard) - 3.3.1
- [Biblioteca Python para a REST API do ThingsBoard](https://github.com/thingsboard/thingsboard-python-rest-client) - 1.3.2
- [Biblioteca para Arduino ThingsBoard Arduino SDK](https://github.com/thingsboard/thingsboard-arduino-sdk) - 0.6.0


## Instalação da plataforma ThingsBoard

O ThingsBoard pode ser instalado em diversos sistemas operativos ou através de Docker. Os tutoriais de instalação podem ser encontrados [aqui](https://thingsboard.io/docs/user-guide/install/installation-options/).

Para desenvolvimento ou servidores com muito poucos recursos pode-se usar a base de dados __PostgresSQL__ e a fila de mensagens __Em Memória__. No entanto, para ambientes de produção esta fila de mensagens não é adequada, para estes é recomendado utilizar a fila de mensagens __Kafka__. Para servidores com menos de 5 mil mensagens por segundo o __PostgresSQL__ é recomendado, no entanto para servidores com maior tráfego e grande número de dispositivos registados, superior a 1 milhão, é recomendado o uso da combinação das bases de dados __PostgresSQL+Cassandra__. A quantidade mínima de RAM recomendada para o servidor é 2GB.

O IST tem disponível uma versão do ThingsBoard "Community Edition" com base de dados PostgresSQL e fila de mensagens Em Memória, instalado num servidor da Rede das Novas Licenciaturas (RNL) com 2 vCPUs e 2GB de RAM. O endereço onde este se encontra disponível é:
- <https://thingsboard.rnl.tecnico.ulisboa.pt>

Para aceder a este servidor são utilizadas as credenciais de acesso que vêm de origem:
- Administrador do sistema
	- Email: sysadmin@thingsboard.org
	- Password: sysadmin
- Administrador do locatário "Tenant"
	- Email: tenant@thingsboard.org
	- Password: tenant

__NOTA: Por questões de segurança, estas credenciais devem ser alteradas uma vez que se defina os responsáveis pelo servidor e plataforma.__

## Níveis de Privilégios
Existe o administrador do sistema que é quem consegue criar novos locatários e administradores de cada locatário. Abaixo deste temos os administradores de locatário, podemos ter neste caso um locatário chamado Instituto Superior Técnico e como administradores as pessoas responsáveis por gerir os dispositivos instalados, por exemplo, uma rede de sensores do IST. Estes poderão, entre muitas outras coisas, criar os dispositivos e gerir quem tem acesso aos mesmos. Os alunos que queiram ter acesso aos sensores do IST terão que pedir uma conta de cliente do locatário do IST. Deste modo é possível controlar quem tem acesso aos dados dos dispositivos. Caso um aluno queira criar os seus próprios dispositivos e os integrar com a plataforma terá de pedir uma conta como administrador do seu próprio locatário, assim agirá como empresa que tem os seus dispositivos e que pode fornecer o acesso dos dados destes aos seus clientes.

## Utilizar Página de Administração
Cada tipo de utilizador verá uma página de administração adequada ao seu nível de privilégios, devido às diferentes funcionalidades a que cada um tem acesso.

### Criar locatários e os seus administradores
O administrador do sistema pode criar novos locatários iniciando sessão na sua conta e indo para a página dos locatários.
No parte superior direita da página existe um símbolo de mais, clicando nele aparece um diálogo para preencher os dados do novo locatário, como se pode ver na figura em baixo.

![](https://github.com/JoaoSaramago/SensorBox-ThingsBoard-SDK/blob/main/wiki/images/criar_locatario.png)

Neste diálogo apenas é obrigatório preencher o título, o perfil de locatário já está selecionado por defeito e fora algum uso especifico não precisa de ser alterado.

Após adicionar o locatário é preciso criar contas para os seus administradores. Para isso deve-se clicar em cima do locatário e selecionar a opção "Gerir administradores de locatários". Depois disso o processo é idêntico ao de adicionar um locatário, clica-se no símbolo mais e introduz-se o e-mail desejado. No final do diálogo deve-se escolher o método de ativação, ou seja, como é que administrador deve criar a sua palavra-passe. É possível visualizar logo o endereço para aceder à página de criação da palavra-passe ou o enviar para o endereço de e-mail inserido, como pode ser visto na figura em baixo.

![](https://github.com/JoaoSaramago/SensorBox-ThingsBoard-SDK/blob/main/wiki/images/criar_admin_locatario.png)

Depois de adicionado pelo menos um administrador já é possível gerir o locatário acedendo à sua página de administração.


### Criar clientes e os seus usuários
O processo de criação de clientes e contas para os seus usuários é muito parecido com o de criação de locatários e os seus administradores. Esta criação faz-se iniciando sessão na conta de um administrador do locatário desejado. Acede-se à página de clientes e clica-se no símbolo mais, insere-se pelo menos o titulo no formulário. Uma vez o cliente adicionado clica-se nele e na página que aparece clica-se em "Gerir usuários". Ao clicar para adicionar um novo usuário apenas o e-mail é obrigatório e no fim deve-se escolher como é apresentado o endereço da página para criação da palavra-passe.


### Criar dispositivos
Um administrador de locatário pode criar novos dispositivos para a sua empresa. Para isso deve aceder, na sua conta, à página "Dispositivos" e clicar no símbolo mais. No diálogo que aparece apenas precisa de escolher o nome do dispositivo. Recomenda-se que sejam adicionadas credenciais para evitar que outras pessoas se consigam fazer passar por este dispositivo, por exemplo, neste trabalho é utilizado o token de acesso. Assim para o dispositivo se conectar ao servidor tem de fornecer as suas credenciais de modo a provar a sua identidade.

### Provisionamento
Para ser possível adicionar dispositivos à plataforma sem ter de os inserir manualmente na página de administração podemos ativar uma técnica de provisionamento de dispositivos. Existem duas possíveis, sendo uma delas permitir a criação de dispositivos pré-provisionados, ou seja, uma empresa fabrica dispositivos e obtém uma lista de IDs únicos de cada um, depois pode adicioná-los em conjunto no ThingsBoard sem ficarem provisionados. Uma vez que um destes dispositivos se tente ligar ao servidor, este confirma se já existe algum registado com o seu ID único mas ainda por provisionar, caso seja verdade este regista-se obtendo credenciais de acesso. A outra técnica é idêntica à primeira mas sem estar limitado a uma lista de dispositivos, consiste em simplesmente deixar todos os dispositivos que tenham as chaves de provisionamento se registarem no ThingsBoard. Esta última opção é a mais adequada para o caso de uso deste trabalho, onde os alunos precisam de adicionar os seus dispositivos, pessoais ou do IST, ao servidor. Com esta última técnica, para se adicionar dispositivos à rede de SensorBoxes do IST já não se teria de pedir a uma administrador para adicionar o dispositivo manualmente, este apenas fornecia as chaves de provisionamento à pessoa em questão e ela conseguiria adicionar o seu próprio dispositivo. No entanto, tal como se fosse adicionado manualmente, a pessoa ao não ser administradora do locatário IST não terá acesso à pagina de administração do dispositivo, apenas à visualização de dados como cliente.

Para se ativar o provisionamento de dispositivos deve-se ir à secção de perfis de dispositivos. Criando um novo perfil ou selecionando um já existente, ao editar encontramos uma secção chamada provisionamento de dispositivos. Nesta podemos escolher entre as duas técnicas ou desativado. Ao escolher qualquer uma das técnicas aparecerão duas chaves de provisionamento que devem ser partilhadas com quem queira adicionar os seus dispositivos ao servidor, como é possível ver na figura em baixo.

![](https://github.com/JoaoSaramago/SensorBox-ThingsBoard-SDK/blob/main/wiki/images/provision.png)

Para pré-provisionar dispositivos deve-se ir à página de gestão de dispositivos e quando se clica em adicionar, em vez de se selecionar adicionar novo dispositivo, deve-se escolher importar dispositivo, o que permite inserir ficheiros com listas de dispositivos.


### Atualizar remotamente
Uma funcionalidade bastante útil para o caso das SensorBoxes é a possibilidade de atualizar o seu firmware remotamente. Estando elas montadas em diversos sítios do IST, ir atualizar uma a uma, caso fosse preciso, seria trabalhoso. Deste modo apenas é necessário carregar o ficheiro com a atualização para o ThingsBoard e relacionar os dispositivos com os seus ficheiros. Caso existam várias SensorBoxes iguais poderá ser criado um perfil de dispositivo que as identifique e como a mesma atualização deve ser feita em todas elas basta atribuir a atualização ao perfil e automaticamente todos os dispositivos associados a esse perfil serão atualizados.

Para carregar o ficheiro de uma atualização para o servidor deve-se ir à página "Atualizações OTA" e clicar no símbolo mais. O título e a versão devem ser os mesmo que foram definidos no ficheiro de código da atualização. Escolhe-se o perfil de dispositivos para qual a atualização fica disponível, não querendo dizer que todos sejam atualizados, apenas que só esse tipo de dispositivos poderá optar por fazer a atualização. Finalmente o ficheiro binários pode ser carregado no servidor ou pode ser fornecido um URL para a localização do ficheiro na internet.

Uma vez a atualização de firmware criada pode se ir à página de perfis de dispositivos atribui-la a todos os dispositivos do perfil, ou ir à pagina dos dispositivos e atribuir individualmente a cada um. Para isso basta clicar em cima do dispositivo desejado, clicar no botão, com o símbolo de um lápis, para editar e depois selecionar a atualização desejada no campo referente ao firmware atribuído, como pode ser visto na figura em baixo.

![](https://github.com/JoaoSaramago/SensorBox-ThingsBoard-SDK/blob/main/wiki/images/ota.png)
