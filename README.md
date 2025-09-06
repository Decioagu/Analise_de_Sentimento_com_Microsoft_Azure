# Analise_de_Sentimento_com_Microsoft_Azure

### Análise de Sentimentos com Language Studio no Azure AI

### Este desafio tem como objetivo praticar e explorar as ferramentas Azure Speech Studio e Language Studio para ampliação de conhecimento.

### Após criação de uma conta Microsoft, foi acessado o Azure Portal no endereço: https://portal.azure.com/?icid=azurefreeaccount#home

### O Azure Portal é pagina na web que permite criar, configurar, monitorar e gerenciar recursos de nuvem da Microsoft Azure, uma plataforma de computação em nuvem da Microsoft. Comparável com à AWS (Amazon Web Services) da Amazon, porem com a vantagem da integração com o ecossistema da Microsoft, o que facilita empresas e usuários que já usam Windows, Office e SQL Server.
---

### O serviço explorado foi "Azure Speech Studio" que é uma ferramenta dentro do ecossistema do "Azure AI", que permite explorar, configurar e testar os serviços de fala em texto ou texto em fala entre outros serviços. Foi realizado um teste no serviço de "Transcrição em tempo real", que é um recurso de transcrição de áudio  em texto em tempo real.

Acesso de Speech Studio pela pagina https://portal.azure.com/?icid=azurefreeaccount#home

![IMAGEM 00](IMAGEM_01.png)

Serviço de "Transcrição em tempo real":

![alt text](IMAGEM_02.png)

Teste de gravação arquivo em áudio na própria pagina de "Transcrição em tempo real":

- Este teste resulta na transcrição de áudio em texto em tempo real de forma automática, simples e intuitiva.

![alt text](IMAGEM_03.png)

### Após a analise do texto transcrito, verifique que o texto não ficou perfeito em sua transcrição, mas confesso que gaguejei e durante minha fala pratiquei vicio de linguagem com a expressão "né" e não foi uma fala natural e continua devido ao nervosismo, porem é impressionante o resultado final. Eu diria que cerca de 95% do áudio foi capturado com perfeição.

---
---

### Outro teste realizado conforme proposta do desafio foi "Language Studio", que é um ambiente online de NLP significa Natural Language Processing (Processamento de Linguagem Natural), um serviço focado em texto. Ele permite criar, teste e ajuste modelos de IA para analisar, interpretar e responder a linguagem natural (humana), sem necessidade de programação.

Acesso de Language Studio pela pagina https://language.cognitive.azure.com/home

![alt text](IMAGEM_04.png)

Acesso ao serviço de "Classificar texto" e "Analise o sentimento e descubra insights":
- Este serviço consiste em identificar sentimentos positivo, negativo e neutro de um texto em linguagem natural sem necessidade de programação.

![alt text](IMAGEM_05.png)

Porem para acesso ao serviço é necessário recurso de assinatura do Azure:

![alt text](IMAGEM_06.png)

É possível criar um serviço de assinatura gratuito da Azure para teste por 30 dias:

![alt text](IMAGEM_07.png)

Após criação de assinatura se faz necessário criar o serviço para acesso a "Analise o sentimento e descubra insights":

![alt text](IMAGEM_08.png)

Clique em "Criar um recurso":

![alt text](IMAGEM_09.png)

Clique em "Aplicativos e Agentes de IA":

![alt text](IMAGEM_10.png)

Clique em "Serviço de Linguagem":

![alt text](IMAGEM_11.png)

Na pagina de "Select additional features" clique me "Continue to create your resource":

![alt text](IMAGEM_12.png)

Em "Create Language" preencha os dados necessário em clique me "Examinar + criar":

![alt text](IMAGEM_14.png)

Finalize o procedimento no botão "Criar":

![alt text](IMAGEM_15.png)

Aguarde alguns segundos até o serviço ser criado:

![alt text](IMAGEM_16.png)

Retorne a pagina https://language.cognitive.azure.com/home
- Acesso ao serviço de "Classificar texto" e "Analise o sentimento e descubra insights"

![alt text](IMAGEM_05.png)

De posse ao serviço de assinatura preencha os campos de "Select an Azure resource": 

![alt text](IMAGEM_18.png)

Para teste foram analisados 3 textos distintos em português:

O primeiro texto foi de natureza negativa:

![alt text](IMAGEM_20.png)

A IA da analise o sentimento obteve sucesso da analise indicando que o texto escrito era de natureza totalmente negativa: 

![alt text](IMAGEM_21.png)

![alt text](IMAGEM_22.png)

O segundo texto foi de natureza positiva:

![alt text](IMAGEM_23.png)

A IA da analise o sentimento obteve sucesso da analise indicando que o texto escrito era de natureza totalmente positivo:

![alt text](IMAGEM_24.png)

![alt text](IMAGEM_25.png)

O terceiro texto foi de natureza mista:

![alt text](IMAGEM_26.png)

A IA da analise o sentimento obteve sucesso da analise indicando que o texto escrito era de natureza mista, parte positiva e parte negativa:

![alt text](IMAGEM_27.png)

![alt text](IMAGEM_28.png)

### A analise de sentimento em texto se mostrou bastante eficiente, apesar do texto escrito analisados serem de natureza bastante simples o retorno da analise foi bastante satisfatório.

---
---







