# Instalação da plataforma ThingsBoard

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

__IMPORTANTE: Por questões de segurança, estas credenciais devem ser alteradas uma vez que se defina os responsáveis pelo servidor e plataforma.__

# Níveis de Privilégios
Existe o administrador do sistema que é quem consegue criar novos locatários e administradores de cada locatário. Abaixo deste temos os administradores de locatário, podemos ter neste caso um locatário chamado Instituto Superior Técnico e como administradores as pessoas responsáveis por gerir os dispositivos instalados, por exemplo, uma rede de sensores do IST. Estes poderão, entre muitas outras coisas, criar os dispositivos e gerir quem tem acesso aos mesmos. Os alunos que queiram ter acesso aos sensores do IST terão que pedir uma conta de cliente do locatário do IST. Deste modo é possível controlar quem tem acesso aos dados dos dispositivos. Caso um aluno queira criar os seus próprios dispositivos e os integrar com a plataforma terá de pedir uma conta como administrador do seu próprio locatário, assim agirá como empresa que tem os seus dispositivos e que pode fornecer o acesso dos dados destes aos seus clientes.

# Utilizar Página de Administração
Cada tipo de utilizador verá uma página de administração adequada ao seu nível de privilégios, devido às diferentes funcionalidades a que cada um tem acesso.

## Criar locatários e os seus administradores
O administrador do sistema pode criar novos locatários iniciando sessão na sua conta e indo para a página dos locatários.
No parte superior direita da página existe um símbolo de mais, clicando nele aparece um diálogo para preencher os dados do novo locatário, como se pode ver na figura em baixo.

![](https://github.com/JoaoSaramago/SensorBox-ThingsBoard-SDK/blob/main/wiki/images/criar_locatario.png)

Neste diálogo apenas é obrigatório preencher o título, o perfil de locatário já está selecionado por defeito e fora algum uso especifico não precisa de ser alterado.

Após adicionar o locatário é preciso criar contas para os seus administradores. Para isso deve-se clicar em cima do locatário e selecionar a opção "Gerir administradores de locatários". Depois disso o processo é idêntico ao de adicionar um locatário, clica-se no símbolo mais e introduz-se o e-mail desejado. No final do diálogo deve-se escolher o método de ativação, ou seja, como é que administrador deve criar a sua palavra-passe. É possível visualizar logo o endereço para aceder à página de criação da palavra-passe ou o enviar para o endereço de e-mail inserido, como pode ser visto na figura em baixo.

![](https://github.com/JoaoSaramago/SensorBox-ThingsBoard-SDK/blob/main/wiki/images/criar_admin_locatario.png)

Depois de adicionado pelo menos um administrador já é possível gerir o locatário acedendo à sua página de administração.


## Criar clientes e os seus usuários
O processo de criação de clientes e contas para os seus usuários é muito parecido com o de criação de locatários e os seus administradores. Esta criação faz-se iniciando sessão na conta de um administrador do locatário desejado. Acede-se à página de clientes e clica-se no símbolo mais, insere-se pelo menos o titulo no formulário. Uma vez o cliente adicionado clica-se nele e na página que aparece clica-se em "Gerir usuários". Ao clicar para adicionar um novo usuário apenas o e-mail é obrigatório e no fim deve-se escolher como é apresentado o endereço da página para criação da palavra-passe.


## Criar dispositivos
Um administrador de locatário pode criar novos dispositivos para a sua empresa. Para isso deve aceder, na sua conta, à página "Dispositivos" e clicar no símbolo mais. No diálogo que aparece apenas precisa de escolher o nome do dispositivo. Recomenda-se que sejam adicionadas credenciais para evitar que outras pessoas se consigam fazer passar por este dispositivo, por exemplo, neste trabalho é utilizado o token de acesso. Assim para o dispositivo se conectar ao servidor tem de fornecer as suas credenciais de modo a provar a sua identidade.

## Provisionamento
Para ser possível adicionar dispositivos à plataforma sem ter de os inserir manualmente na página de administração podemos ativar uma técnica de provisionamento de dispositivos. Existem duas possíveis, sendo uma delas permitir a criação de dispositivos pré-provisionados, ou seja, uma empresa fabrica dispositivos e obtém uma lista de IDs únicos de cada um, depois pode adicioná-los em conjunto no ThingsBoard sem ficarem provisionados. Uma vez que um destes dispositivos se tente ligar ao servidor, este confirma se já existe algum registado com o seu ID único mas ainda por provisionar, caso seja verdade este regista-se obtendo credenciais de acesso. A outra técnica é idêntica à primeira mas sem estar limitado a uma lista de dispositivos, consiste em simplesmente deixar todos os dispositivos que tenham as chaves de provisionamento se registarem no ThingsBoard. Esta última opção é a mais adequada para o caso de uso deste trabalho, onde os alunos precisam de adicionar os seus dispositivos, pessoais ou do IST, ao servidor. Com esta última técnica, para se adicionar dispositivos à rede de SensorBoxes do IST já não se teria de pedir a uma administrador para adicionar o dispositivo manualmente, este apenas fornecia as chaves de provisionamento à pessoa em questão e ela conseguiria adicionar o seu próprio dispositivo. No entanto, tal como se fosse adicionado manualmente, a pessoa ao não ser administradora do locatário IST não terá acesso à pagina de administração do dispositivo, apenas à visualização de dados como cliente.

Para se ativar o provisionamento de dispositivos deve-se ir à secção de perfis de dispositivos. Criando um novo perfil ou selecionando um já existente, ao editar encontramos uma secção chamada provisionamento de dispositivos. Nesta podemos escolher entre as duas técnicas ou desativado. Ao escolher qualquer uma das técnicas aparecerão duas chaves de provisionamento que devem ser partilhadas com quem queira adicionar os seus dispositivos ao servidor, como é possível ver na figura em baixo.

![](https://github.com/JoaoSaramago/SensorBox-ThingsBoard-SDK/blob/main/wiki/images/provision.png)

Para pré-provisionar dispositivos deve-se ir à página de gestão de dispositivos e quando se clica em adicionar, em vez de se selecionar adicionar novo dispositivo, deve-se escolher importar dispositivo, o que permite inserir ficheiros com listas de dispositivos.


## Atualizar remotamente
Uma funcionalidade bastante útil para o caso das SensorBoxes é a possibilidade de atualizar o seu firmware remotamente. Estando elas montadas em diversos sítios do IST, ir atualizar uma a uma, caso fosse preciso, seria trabalhoso. Deste modo apenas é necessário carregar o ficheiro com a atualização para o ThingsBoard e relacionar os dispositivos com os seus ficheiros. Caso existam várias SensorBoxes iguais poderá ser criado um perfil de dispositivo que as identifique e como a mesma atualização deve ser feita em todas elas basta atribuir a atualização ao perfil e automaticamente todos os dispositivos associados a esse perfil serão atualizados.

Para carregar o ficheiro de uma atualização para o servidor deve-se ir à página "Atualizações OTA" e clicar no símbolo mais. O título e a versão devem ser os mesmo que foram definidos no ficheiro de código da atualização. Escolhe-se o perfil de dispositivos para qual a atualização fica disponível, não querendo dizer que todos sejam atualizados, apenas que só esse tipo de dispositivos poderá optar por fazer a atualização. Finalmente o ficheiro binários pode ser carregado no servidor ou pode ser fornecido um URL para a localização do ficheiro na internet.

Uma vez a atualização de firmware criada pode se ir à página de perfis de dispositivos atribui-la a todos os dispositivos do perfil, ou ir à pagina dos dispositivos e atribuir individualmente a cada um. Para isso basta clicar em cima do dispositivo desejado, clicar no botão, com o símbolo de um lápis, para editar e depois selecionar a atualização desejada no campo referente ao firmware atribuído, como pode ser visto na figura em baixo.

![](https://github.com/JoaoSaramago/SensorBox-ThingsBoard-SDK/blob/main/wiki/images/ota.png)




# Utilizar a REST API
Para se interagir, através de uma aplicação, com o servidor ThingsBoard e os seus dispositivos usa-se a REST API. Esta pode ser usada diretamente através de pedidos HTTP ou pode ser usada com recurso a bibliotecas criadas em várias linguagens de programação que abstraem os pedidos HTTP. A opção escolhida neste trabalho foi utilizar a biblioteca em Python por simplificar o código necessário comparando com o uso direto da REST API e por Python ser das linguagens mais usadas pelos alunos do IST. Há que ter em atenção ao se usar a biblioteca pois esta está separada em funcionalidades da versão gratuita e as funcionalidades da versão paga, neste trabalho apenas é usada a versão gratuita denominada por "ce", que significa Community Edition ou "Edição da Comunidade".

## Iniciar sessão
Depois de a biblioteca Python "tb-rest-client" ter sido instalada no ambiente de desenvolvimento podemos iniciar sessão, como utilizador, da seguinte forma:

```python 
from tb_rest_client.rest_client_ce import *
from tb_rest_client.rest import ApiException

base_url = "thingsboard.rnl.tecnico.ulisboa.pt"
server_url = "https://" + base_url

username = "tenant@thingsboard.org"
password = "tenant"

with RestClientCE(base_url=server_url) as rest_client:
    try:
        rest_client.login(username=username, password=password)
        print("Inicio de sessao feito com sucesso!")
        
        ... # Executar novos pedidos a API aqui

    except ApiException as e:
        print(e)
```

Uma vez a sessão iniciada já dispomos do token necessário para nos identificarmos perante a API e assim já a podemos utilizar. 

## Acionar atuadores
Após se iniciar sessão podemos acionar os atuadores com o seguinte código:

```python
actuators_deviceID_str = "970a00b0-1d7f-11ec-a892-475609c76ca2"
actuators_deviceID = DeviceId('DEVICE', actuators_deviceID_str)

request = {
    "method": "setBuzzer",
    "params": {
        "value": True
    }
}
response = rest_client.handle_two_way_device_rpc_request(actuators_deviceID, request)
```

O ID do dispositivo pode ser obtido através da página do dispositivo. Este deve ser definido como o objeto DeviceID para poder ser usado na biblioteca, este representa a string com o ID e o tipo de entidade em questão, neste caso um dispositivo, mas poderia noutra situação referir-se a um ID de um ativo. Depois de acordo com a documentação dos pedidos RPC formulamos o corpo do pedido a ser enviado, o nome do método RPC e os parâmetros a enviar.


## Receber dados de sensores
Para recebermos os dados dos sensores temos de abrir um WebSocket com o servidor e subscrever aos dispositivos que desejamos. Isto é algo que a biblioteca Python do ThingsBoard não faz e que teremos de fazer manualmente. Para isso instala-se a biblioteca "websocket". O código para subscrever a dados de sensores de dispositivos é o seguinte:

```python
import json
import websocket
import _thread
import ssl
from tb_rest_client.rest_client_ce import *
from tb_rest_client.rest import ApiException

base_url = "thingsboard.rnl.tecnico.ulisboa.pt"
server_url = "https://" + base_url
username = "tenant@thingsboard.org"
password = "tenant"

sensors_deviceID_str = "970a00b0-1d7f-11ec-a892-475609c76ca2"

with RestClientCE(base_url=server_url) as rest_client:
    def on_message(ws, message):
        msg = json.loads(message)
        sensors_data = msg["data"]
        if not sensors_data:
            print(message)
            return
        if 'light_intensity' in sensors_data:
            intensity = sensors_data["light_intensity"][0][1]
            print("Intensidade da Luz:", intensity)

    def on_error(ws, error):
        print(error)

    def on_close(ws, close_status_code, close_msg):
        print("### WebSocket fechado ###")

    def on_open(ws):
        def run(*args):
            sub_cmd = {
                "tsSubCmds": [{
                    "entityType": "DEVICE",
                    "entityId": sensors_deviceID_str,
                    "scope": "LATEST_TELEMETRY",
                    "cmdId": 1
                }],
                "historyCmds": [],
                "attrSubCmds": []
            }
            sub_cmd_str = json.dumps(sub_cmd)
            ws.send(sub_cmd_str)
            print("Subscrito aos sensores!")
        _thread.start_new_thread(run, ())

    try:
        rest_client.login(username=username, password=password)
        print("Inicio de sessao feito com sucesso!")
        token = rest_client.configuration.api_key["X-Authorization"]
        ws_url = "wss://" + base_url + "/api/ws/plugins/telemetry?token=" + token
        ws = websocket.WebSocketApp(ws_url, on_open=on_open, on_message=on_message, on_error=on_error, on_close=on_close)
        ws.run_forever(sslopt={"cert_reqs": ssl.CERT_NONE})
    except ApiException as e:
        print(e)
```

Após o inicio de sessão guardamos o token recebido (linha 52) para conseguirmos abrir o WebSocket. Neste código abrimos um WebSocket seguro "wss://" pois o servidor tem certificado TLS, caso contrário seria "ws://". No entanto, devido a um erro durante a verificação de certificado desativamos a verificação, caso contrário a solução seria descarregar o certificado e inseri-lo no código. Uma vez aberto é executada a função `on_open(...)`, onde criamos o comando de subscrição à telemetria do dispositivo desejado e enviamos. Assim sempre que for recebida uma mensagem será executada a função `on_message(...)` onde filtramos e verificamos os dados recebidos. Deve ser tido em consideração o tempo que demora a executar esta função, pois isso impede a receção de novas mensagens atempadamente. Assim é recomendado abrir novas threads para a manipulação dos dados recebidos.
