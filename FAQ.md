Aqui pode encontrar questões frequentes e as respostas a estas.

- ### Estou a fazer um projeto e preciso que o meu computador tenha acesso aos dados dos meus sensores. Como faço?
    - **1º Passo** - Pedir uma conta de Locatário ao Administrador do Sistema. Deste modo poderás agir como empresa e ter a tua própria rede de sensores.
    - **2º Passo** - Inicia sessão como administrador do teu Locatário e adiciona os teus dispositivos seguindo este [tutorial](https://github.com/JoaoSaramago/SensorBox-ThingsBoard-SDK/wiki/Plataforma-de-IoT-ThingsBoard#criar-dispositivos). Um dispositivo pode ser, por exemplo, o microcontrolador onde os teus sensores estão ligados, este é quem estará a enviar os dados dos sensores para a Internet.
    - **3º Passo** - Integra a biblioteca, aqui criada, no código do teu dispositivo seguindo este [tutorial](https://github.com/JoaoSaramago/SensorBox-ThingsBoard-SDK/wiki/Biblioteca-SensorBox-ThingsBoard-SDK).
    - **4º Passo** - Uma vez o teu dispositivo a comunicar e a enviar os dados dos sensores para o ThingsBoard, estes podem ser visualizados na página do próprio dispositivo, clicando em cima do nome deste na página Dispositivos. Para aceder a estes dados através de uma outra aplicação usa a [REST API](https://thingsboard.io/docs/reference/rest-api/) do ThingsBoard. Podes a utilizar diretamente através de pedidos HTTP ou usar uma das bibliotecas existentes para diferentes linguagens de programação. Através deste [tutorial](https://github.com/JoaoSaramago/SensorBox-ThingsBoard-SDK/wiki/Plataforma-de-IoT-ThingsBoard#utilizar-a-rest-api) podes ver como utilizar a biblioteca em Python para comunicar com a REST API. De notar que para subscreveres em tempo real aos dados dos sensores terás de usar WebSockets, o que está explicado também no mesmo tutorial.

- ### Pretendo ligar o meu dispositivo a uma rede Wi-Fi Eduroam (WPA2 Enterprise), posso usar a biblioteca criada para isso? Se sim, Como faço?
    - Atualmente não é possível. Foi adicionada experimentalmente a funcionalidade ao ESP32 de se ligar a redes Wi-Fi com segurança WPA2 Enterprise, no entanto, não se encontra a funcionar com a rede Eduroam do IST pelo menos. Possivelmente existe a necessidade de adicionar o certificado CA do IST aquando a tentativa de ligação à rede.


- ### Tenho vários dispositivos para ligar ao ThingsBoard, existe maneira mais prática de os adicionar sem ser individualmente através da Página de Administração? Como faço?
    - Sim existe, podes ativar uma técnica de provisionamento de dispositivos seguindo este [tutorial](https://github.com/JoaoSaramago/SensorBox-ThingsBoard-SDK/wiki/Plataforma-de-IoT-ThingsBoard#provisionamento). Uma vez ativada, programa os teus dispositivos para se provisionarem de acordo com estas [instruções](https://github.com/JoaoSaramago/SensorBox-ThingsBoard-SDK/wiki/Plataforma-de-IoT-ThingsBoard#provisionamento). Uma vez isto feito os dispositivos registam-se no ThingsBoard sem a necessidade de o fazer na Página de Administração, no entanto tem atenção para não partilhares os dados secretos de provisionamento. 


- ### Pretendo instalar o meu dispositivo num lugar com mau acesso, é possível futuramente atualizar o seu código remotamente? Como faço?
    - Sim, é possível. No entanto, antes de o instalares confirma que o código do dispositivo está preparado para receber atualizações remotas. Podes o fazer seguindo estas [instruções](https://github.com/JoaoSaramago/SensorBox-ThingsBoard-SDK/wiki/Biblioteca-SensorBox-ThingsBoard-SDK#atualiza%C3%A7%C3%B5es-remotas-ota). Uma vez que queiras atualizar o teu dispositivo podes usar a tua Página de Administração para o fazer, seguindo este [tutorial](https://github.com/JoaoSaramago/SensorBox-ThingsBoard-SDK/wiki/Plataforma-de-IoT-ThingsBoard#atualizar-remotamente).


- ### Enviei do dispositivo para o ThingsBoard dados de um sensor com o nome errado e queria corrigir. Como faço?
    - Não é possível alterar a telemetria guardada no ThingsBoard, toda a telemetria que for enviada por um dispositivo fica guardada e pode ser visualizada na sua página. Assim o que podes fazer é corrigir o nome do sensor no dispositivo e uma vez que seja enviada nova telemetria aparecerá também o nome correto do sensor no ThingsBoard. Depois para utilizações através da REST API basta ignorar que a telemetria errada alguma vez existiu. Caso contrário a solução seria apagar o dispositivo e o criar novamente, mas isso implica perder toda a telemetria alguma vez enviada por esse dispositivo.


- ### Posso usar um computador como dispositivo que envia dados de sensores, por exemplo, um Raspberry Pi? Como faço?
    - Sim, é possível. Embora esta biblioteca seja para microcontroladores Arduino e similares, o ThingsBoard possui uma [biblioteca](https://thingsboard.io/docs/reference/python-client-sdk/) em Python que usa igualmente a API dos Dispositivos, esta funciona através de MQTT, para comunicar com o servidor.