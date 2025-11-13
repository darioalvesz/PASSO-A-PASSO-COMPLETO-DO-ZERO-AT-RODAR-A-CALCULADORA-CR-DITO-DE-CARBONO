Parte 1 – Baixar e instalar o VS Code

1 - Acesse o site oficial

Abra seu navegador e entre no site:

➡ https://code.visualstudio.com/

2. Baixe o VS Code

Clique no botão Download (ele detecta automaticamente Windows/Mac/Linux).

3. Instale

Depois que o download terminar:
	•	clique no arquivo .exe
	•	marque I accept the agreement
	•	vá clicando em Next
	•	deixe habilitada a opção
✔ Add “Open with Code” to context menu
	•	clique em Install

Quando terminar, o VS Code vai abrir.



Parte 2 – Instalar o Python

Para rodar o Flask e a calculadora, você precisa do Python.

1. Vá ao site:

➡ https://www.python.org/downloads/

2. Baixe a versão mais recente (ex.: Python 3.12)

3. Muito importante:

Durante a instalação, marque a opção:

Add Python to PATH

Depois clique em Install Now.



Parte 3 – Instalar as extensões no VS Code

Com o VS Code aberto:

1. Abra o menu de extensões

No lado esquerdo clique no ícone com 4 quadradinhos (EXTENSIONS).

2. Pesquise e instale:

 Python
(Feito pela Microsoft)

 Flask Snippets (opcional, ajuda com trechos prontos)
 Pylance
(melhora a inteligência no código)

 Live Server (caso seu projeto tenha partes em HTML)



Parte 4 – Baixar os arquivos da Calculadora APS CO2

no website, existe um link que te direciona para o download do .zip com os arquivos necessários para usar a calculadora.

1 - Entre no site

2 - faça o download clicando no botão

3. Extraia o arquivo .rar

Para isso você precisa do WinRAR ou 7zip:
	•	WinRAR: https://www.win-rar.com/download.html
	•	7zip: https://www.7-zip.org/

Depois:
	•	clique com botão direito no arquivo APS-CO2.rar
	•	escolha Extract here ou Extrair aqui

Isso vai criar uma pasta com os arquivos do projeto.


Parte 5 – Abrir o projeto no VS Code
	1.	Abra o VS Code
	2.	Clique: File → Open Folder
	3.	Selecione a pasta APS-CO2 (a que você extraiu)

O projeto deve abrir com todos os arquivos visíveis no lado esquerdo.



Parte 6 – Criar o ambiente virtual (muito importante)

O Python usa “ambientes virtuais” para instalar pacotes sem bagunçar o sistema.

1. Abra o terminal do VS Code:

Menu Terminal → New Terminal

Vai abrir uma janelinha embaixo.

2. Crie o ambiente:

Digite:

python -m venv venv

Isso cria uma pasta venv dentro do projeto.

3. Ative o ambiente:

No Windows:

venv\Scripts\activate

No Mac/Linux:

source venv/bin/activate

Quando funcionar, o terminal vai mostrar algo como:

(venv) c:\APS-CO2>



Parte 7 – Instalar o Flask (e outras dependências)

Com o ambiente ativado, instale o Flask:

pip install flask

Se o projeto tiver um arquivo chamado requirements.txt, melhor ainda.

Então basta rodar:

pip install -r requirements.txt

Isso instala tudo que o projeto precisa (Flask, etc.)



Parte 8 – Localizar o arquivo que inicia o site

Normalmente, projetos Flask têm um desses arquivos:
	•	app.py
	•	main.py
	•	server.py
	•	run.py

Se o arquivo estiver dentro de uma pasta chamada src, backend ou app, abra essa pasta.

O arquivo geralmente contém algo assim:

app = Flask(_name_)

if _name_ == '_main_':
    app.run()

Esse é o arquivo certo.



Parte 9 – Rodar o site / calculadora

No terminal (com o ambiente ativado), execute:

python app.py

Se tudo estiver certo, você verá algo como:

Running on http://127.0.0.1:5000

Isso significa que seu site está rodando!

Agora basta abrir o navegador e acessar:

➡ http://127.0.0.1:5000

Sua calculadora APS-CO2 estará lá.



Parte 10 – Usando a calculadora

Assim que o site abrir no navegador:
	1.	Preencha os campos solicitados
	2.	Clique no botão de calcular
	3.	O resultado aparecerá na tela

Se o projeto incluir arquivos HTML (como index.html), eles devem estar dentro de uma pasta normalmente chamada:
	•	templates
	•	static

O Flask cuida de conectar isso automaticamente.
