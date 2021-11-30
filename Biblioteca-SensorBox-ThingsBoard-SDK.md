# Dependências externas
A biblioteca depende de software externo para o seu funcionamento, para que esta funcione é preciso cumprir os seguintes requisitos.

## Microcontroladores
A biblioteca foi criada com os microcontroladores ESP32, ESP8266 e Arduino Uno com placa Wi-Fi em mente. Assim, estes são os únicos que se pode dizer ser compatíveis e terem sido testados. O uso da biblioteca com qualquer outro microcontrolador não é garantido que funcione como descrito neste trabalho. O Arduino Uno tem as funcionalidades limitadas ao envio de telemetria e atributos.

Para utilizar o ESP32 e o ESP8266 no Arduino IDE é preciso lá instalar os seus SDKs, as versões utilizadas foram:

- __ESP32__ - Versão 1.0.6

- __ESP8266__ - Versão 2.7.4, a biblioteca oficial do ThingsBoard não é atualmente compatível com versões iguais ou superiores à 3.0.0.


## Bibliotecas
Tanto a biblioteca criada como a biblioteca oficial do ThingsBoard, em que esta se baseia, usam bibliotecas externas. Para garantir que a biblioteca funciona corretamente e como descrito neste trabalho é preciso usar as seguintes bibliotecas externas:

- __Arduino ThingsBoard SDK__ - Versão 0.6.0, esta é a biblioteca oficial do ThingsBoard.

- __PubSubClient__ - Versão 2.8.0

- __ArduinoJson__ - Versão 6.18.4


No caso de ser usado o Arduino Uno é preciso instalar ainda as seguintes bibliotecas:

- __ArduinoHttpClient__ - Versão 0.4.0
- __WiFiEspAT__ - Versão 1.3.1


# Ambiente de desenvolvimento
Para programar os microcontroladores foi escolhido o Arduino IDE por ser um IDE simples de usar e dedicado à programação deste tipo de dispositivos. Este IDE, de origem, só traz o software necessário para programar microcontroladores da empresa Arduino. A versão do IDE utilizado foi a 1.8.10. Este trabalho foi desenvolvido em Windows e em MacOS.


## Instalar microcontroladores no Arduino IDE
Para se poder programar placas com o ESP32 ou com o ESP8266 no Arduino IDE é preciso instalar o software que saiba lidar com essas placas através do Gestor de Placas. Para instalar o ESP32 deve ser seguido este [tutorial](https://randomnerdtutorials.com/installing-the-esp32-board-in-arduino-ide-windows-instructions/). Instalar o ESP8266 é um processo quase idêntico, apenas muda o URL adicionado nas Preferências, como se pode ver neste [tutorial](https://randomnerdtutorials.com/how-to-install-esp8266-board-arduino-ide/). Ao instalar a versão 2.7.4 do ESP8266 no MacOS 11.4 ocorre um erro ao tentar compilar o código para o microcontrolador. O erro encontrado está descrito como problema no repositório do software do ESP8266 para o Arduino IDE, a solução para o mesmo encontra-se na mesma [publicação](https://github.com/esp8266/Arduino/issues/7763), onde referem que se deve substituir duas linhas na biblioteca PySerial.


## Instalar bibliotecas no Arduino IDE 
As bibliotecas podem ser instaladas de duas formas, através do gestor de bibliotecas ou através de um ficheiro .zip. Para instalar a biblioteca da SensorBox terá de usar o ficheiro .zip pois a biblioteca não se encontra listada no gestor de bibliotecas. Assim o ficheiro .zip deve ser descarregado do repositório e instalado seguindo o [tutorial](https://www.arduino.cc/en/guide/libraries) adequado. O tutorial indicado também mostra como instalar bibliotecas com o gestor de bibliotecas, útil para a instalação das dependências externas.


# Ligação ao Wi-Fi
Esta biblioteca foi criada num ambiente de desenvolvimento com uma rede Wi-Fi que possui o modo de autenticação WPA2-PSK, a tradicional rede Wi-Fi residencial com uma SSID e uma palavra-passe pré-partilhada. No IST a rede Wi-Fi usada é a Eduroam, cujo o modo de autenticação é o WPA2 Enterprise, este tipo requer que o utilizador tenha um nome de utilizador registado e uma palavra-passe, portanto requer que a biblioteca use outro método de autenticação para se ligar à rede Wi-Fi.
Apesar de não ter sido possível testar, foi adicionado ao ESP32 a funcionalidade de se conseguir conectar a redes com WPA2 Enterprise, para a implementar foram seguidos os exemplos deste [repositório](https://github.com/martinius96/ESP32-eduroam).




# Como utilizar
Para se utilizar a biblioteca tem de se a incluir no inicio do ficheiro de código:

\begin{lstlisting}[language=Arduino, basicstyle=\linespread{0.9}\ttfamily]
#include <SensorBoxTB.h>
\end{lstlisting}

## Iniciar e manter comunicações
O microcontrolador pode se ligar a redes com autenticação WPA2-PSK e WPA2 Enterprise, sendo que a última opção não foi testada por falta de acesso a uma rede deste tipo, como explicado anteriormente.
Para iniciar a configuração das comunicações deve se definir globalmente o nome da rede Wi-Fi, a password, o servidor do ThingsBoard e o \textit{token} de acesso do dispositivo:

\begin{lstlisting}[language=Arduino, basicstyle=\linespread{0.9}\ttfamily]
char* ssid = "your-ssid";
char* password = "your-password";
char* thingsboard_server = "thingsboard_ip_or_hostname";
char* token = "device_token";
\end{lstlisting}

Para se ligar a uma rede WPA2 Enterprise, como a Eduroam, deve-se ainda definir o nome de utilizador:

\begin{lstlisting}[language=Arduino, basicstyle=\linespread{0.9}\ttfamily]
char* username = "your-username";
\end{lstlisting}

Depois deve ser criado o objeto SensorBox, o termo usado pela biblioteca para definir o dispositivo com sensores e atuadores:

\begin{lstlisting}[language=Arduino, basicstyle=\linespread{0.9}\ttfamily]
SensorBox sb(ssid, password, thingsboard_server, token);  // WPA2-PSK 
// ou
SensorBox sb(ssid, username, password, thingsboard_server, token);  // WPA2 Enterprise
\end{lstlisting}

Para inicializar as comunicações, isto é, ligar à rede WiFi e ao servidor do ThingsBoard, usar dentro da função \texttt{setup()} o seguinte:

\begin{lstlisting}[language=Arduino, basicstyle=\linespread{0.9}\ttfamily]
void setup() {
  ...
  sb.initComms();
  ...
}
\end{lstlisting}

De modo a manter as comunicações abertas deve ser sempre executado na função \texttt{loop()} o seguinte:

\begin{lstlisting}[language=Arduino, basicstyle=\linespread{0.9}\ttfamily]
void loop() {
  ...
  sb.loop();
}
\end{lstlisting}


## Publicar detalhes do dispositivo
Podemos publicar os detalhes dos dispositivos como atributos, por exemplo, informações como unidades das medições feitas e versão de \textit{firmware} usado. Devemos definir globalmente uma lista de objetos DeviceDetails, este objeto é criado com duas listas de caracteres a representar a informação que se quer enviar. No seguinte exemplo, primeiro temos o nome do sensor e seguidamente a unidade dos valores que este envia.

\begin{lstlisting}[language=Arduino, basicstyle=\linespread{0.9}\ttfamily]
DeviceDetails details[] = {
  { "humidity", "%" },
  { "motion",   "boolean" },
  { "buzzer",   "boolean" },
  ...
};
\end{lstlisting}

De forma a enviar estes dados para o servidor deve-se chamar a seguinte função após se inicializar as comunicações:

\begin{lstlisting}[language=Arduino, basicstyle=\linespread{0.9}\ttfamily]
sb.sendDeviceDetails(details, COUNT_OF(details));
\end{lstlisting}


## Publicar dados de sensores
O envio de dados dos sensores é feito da seguinte forma para variáveis \texttt{float} ou \texttt{int}:

\begin{lstlisting}[language=Arduino, basicstyle=\linespread{0.9}\ttfamily]
sb.sendTelemetryFloat("temperature", temperatureValue);  
sb.sendTelemetryInt("humidity", humidityValue);
\end{lstlisting}

Mais tipos de variáveis podem ser enviadas usando os métodos adequados, podem ser consultados na documentação da biblioteca oficial do ThingsBoard.


## Receber comandos para atuadores
Para receber informações que manipulem atuadores, por exemplo, ligar um \acs{LED}, é preciso estar subscrito a essas mensagens. Para isso o ThingsBoard usa \acs{RPC}, chamada de procedimento remoto, isto é, através da \acs{API} do ThingsBoard é possível executar funções do microcontrolador e receber os resultados remotamente. As funções a serem executadas devem ser criadas da seguinte forma:

\begin{lstlisting}[language=Arduino, basicstyle=\linespread{0.9}\ttfamily]
RPC_Response processSetLetIntensity(const RPC_Data &data) {
  // exemplo
  led_intensity = data["value"];
  ...
  return RPC_Response("led_intensity", led_intensity);
}
\end{lstlisting}

A variável \texttt{data} contém uma lista com a informação recebida do ThingsBoard, necessária para executar a função, neste caso o valor para a intensidade chama-se \texttt{value} mas poderia ter sido enviado com qualquer outro nome. No final da função devolvemos o resultado desta como se fosse uma variável, neste caso enviamos a variável \texttt{led\_intensity} com o valor recebido para confirmar que a função foi corretamente executada e que foi lido o valor correto.

Para o dispositivo saber a que \acs{RPC}s deve subscrever cria-se a lista com estes, sendo o primeiro argumento o nome público do processo que é chamado pela \acs{API} e o segundo argumento é a função que é desencadeada por essa chamada:

\begin{lstlisting}[language=Arduino, basicstyle=\linespread{0.9}\ttfamily]
RPC_Callback callbacks[] = {
  {"setLetIntensity", processSetLetIntensity},
};
\end{lstlisting}

Com fim a subscrever aos \acs{RPC}s executa-se o seguinte método após se inicializar as comunicações:

\begin{lstlisting}[language=Arduino, basicstyle=\linespread{0.9}\ttfamily]
sb.subscribeActuatorsCmds(callbacks, COUNT_OF(callbacks));
\end{lstlisting}

Uma vez isto feito, o microcontrolador estará subscrito às mensagens \acs{RPC} e chamará as funções adequadas quando as receber.


## Provisionamento de dispositivos
Para fazer o provisionamento do dispositivo, assumindo que as configurações necessárias do servidor já estão feitas, deve-se inicializar o objeto \texttt{SensorBox} de outra maneira. Deve ser fornecido o nome desejado para o dispositivo, a chave de provisionamento e a palavra secreta de provisionamento. Ambas as últimas já devem ter sido configuradas no servidor.

\begin{lstlisting}[language=Arduino, basicstyle=\linespread{0.9}\ttfamily]
char* device_name = "your-device_name";
char* provision_device_key = "provision-device-key";
char* provision_device_secret = "provision-device-secret";

SensorBox sb(ssid, password, thingsboard_server, device_name, provision_device_key, provision_device_secret);  //WPA2-PSK
// ou
SensorBox sb(ssid, username, password, thingsboard_server, device_name, provision_device_key, provision_device_secret);  //WPA2 Enterprise
\end{lstlisting}

Uma vez o provisionamento feito, o token do dispositivo será guardado na \acs{EEPROM}, deste modo das próximas vezes que o microcontrolador for ligado usará logo o \textit{token} em vez de tentar fazer novo provisionamento de um dispositivo que agora já existe. Caso se queira apagar o \textit{token} da \acs{EEPROM} deverá se chamar a seguinte função:

\begin{lstlisting}[language=Arduino, basicstyle=\linespread{0.9}\ttfamily]
clearSavedToken();
\end{lstlisting}

Esta pode ser chamada num ficheiro de código de Arduino vazio, apenas importando a biblioteca SensorBox. Deste modo já se pode fazer um novo provisionamento sem o código tentar utilizar imediatamente o \textit{token} que estava guardado. 


## Atualizações Remotas (OTA)
Para ser possível atualizar remotamente o \textit{firmware} do microcontrolador, ou seja, o código do programa que está a ser executado, é preciso que este subscreva às mensagens que o avisam sobre atualizações existentes. No código do microcontrolador deve estar definido o titulo do \textit{firmware} e a sua versão, por exemplo:

\begin{lstlisting}[language=Arduino, basicstyle=\linespread{0.9}\ttfamily]
#define CURRENT_FIRMWARE_TITLE    "Indoor Air Sensors FW"
#define CURRENT_FIRMWARE_VERSION  "1.0.2"
\end{lstlisting}

Depois das comunicações estarem inicializadas podemos subscrever às mensagens sobre atualizações:

\begin{lstlisting}[language=Arduino, basicstyle=\linespread{0.9}\ttfamily]
sb.checkFirmwareUpdates(CURRENT_FIRMWARE_TITLE,CURRENT_FIRMWARE_VERSION);
\end{lstlisting}

Uma vez isto feito, sempre que o servidor disponibilizar novas atualizações para este dispositivo ele atualizará automaticamente. Há que ter em atenção ao atualizar dispositivos que corram no seu código alguma técnica de provisionamento e assim tenham na \acs{EEPROM} o \textit{token} guardado, este poderá ser apagado durante a atualização, caso isso aconteça, como o dispositivo já existe não se conseguirá provisionar novamente nem obter o seu \textit{token}.