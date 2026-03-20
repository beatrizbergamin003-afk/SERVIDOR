<h1>MÉTODO GET E POST (✿ ͡❛ ͜ʖ ͡❛)<h1>
<img width="1918" height="1020" alt="Captura de tela 2026-03-20 101223" src="https://github.com/user-attachments/assets/fc959780-d554-4502-985a-488f997b7807" />

<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Explicação do Código Python - Servidor HTTP</title>
</head>
<body>

<h1>Explicação do Código (ɔ◔‿◔)ɔ ♥</h1>

<pre>
# Importa classes necessárias para criar um servidor HTTP
from http.server import HTTPServer, BaseHTTPRequestHandler

# Cria uma classe chamada Servidor que herda funcionalidades do BaseHTTPRequestHandler
class Servidor(BaseHTTPRequestHandler):

   <h1> # Método responsável por lidar com requisições GET
    def do_GET(self): (✿◠‿◠)  </h1>
        # Envia o código de resposta HTTP 200 (sucesso)
        self.send_response(200)

        # Finaliza o cabeçalho da resposta
        self.end_headers()

        # Envia uma mensagem de resposta para o cliente
        self.wfile.write(b"Servidor funcionando com GET")


    <h1># Método responsável por lidar com requisições POST
    def do_POST(self): ≧◠ᴥ◠≦✊</h1>

        # Obtém o tamanho dos dados enviados pelo cliente (Content-Length)
        tamanho = int(self.headers['Content-Length'])

        # Lê os dados enviados na requisição com base no tamanho informado
        dados = self.rfile.read(tamanho)

        # Exibe no terminal os dados recebidos (convertendo de bytes para texto)
        print("Dados recebidos:", dados.decode())

        # Envia resposta HTTP 200 (sucesso)
        self.send_response(200)

        # Finaliza o cabeçalho da resposta
        self.end_headers()

        # Envia uma mensagem de confirmação para o cliente
        self.wfile.write(b"POST recebido")


# Cria e inicia o servidor no endereço 0.0.0.0 e porta 8000
# 0.0.0.0 significa que o servidor aceita conexões de qualquer IP
HTTPServer(("0.0.0.0", 8000), Servidor).serve_forever()
</pre>

<h2>Resumo</h2>
<p>
Esse código cria um servidor simples em Python que:
</p>
<ul>
    <li>Responde a requisições <strong>GET</strong> com uma mensagem de funcionamento</li>
    <li>Recebe dados via <strong>POST</strong> e mostra no terminal</li>
    <li>Retorna uma confirmação ao cliente após receber o POST</li>
</ul>

</body>
</html>

<!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Servidor Python - Estilo VS Code</title>
    <!DOCTYPE html>
<html lang="pt-BR">
<head>
    <meta charset="UTF-8">
    <title>Servidor em Python</title>


  
<h1>💻 Servidor simples em Python</h1>

<div class="box">
<h2>📌 Código</h2>

<p>
Esse código cria um servidor simples usando Python. Ele responde quando alguém acessa pelo navegador.
</p>

<div class="code">
<pre>
<span class="keyword">from</span> http.server <span class="keyword">import</span> HTTPServer, BaseHTTPRequestHandler

<span class="keyword">class</span> Servidor(BaseHTTPRequestHandler):

<span class="highlight">
    <span class="comment"># Método que responde quando o navegador acessa</span>
    <span class="keyword">def</span> <span class="function">do_GET</span>(self):
</span>
        self.send_response(200)
        self.end_headers()
        self.wfile.write(<span class="string">b"Servidor funcionando"</span>)
</pre>
</div>

<p>
Quando alguém entra no endereço do servidor, esse trecho é executado e envia a resposta.
</p>

</div>

<div class="box">
<h2>🔌 Porta</h2>

<p>
A porta é o número que define por onde o servidor vai receber conexões.
</p>

<div class="code">
HTTPServer(("0.0.0.0", 8000), Servidor)
</div>

<p>
Aqui está sendo usada a porta <strong>8000</strong>.  
Para acessar, basta abrir:
</p>

<p><strong>http://localhost:8000</strong></p>

</div>

<div class="box">
<h2>💻 Terminal</h2>

<p>
O terminal é onde o código roda e onde aparecem as informações do servidor.
</p>

<p>
Exemplo:
</p>

<div class="code">
GET / HTTP/1.1 200  
Dados recebidos: {"nome": "Beatriz"}
</div>

<p>
Assim, dá pra acompanhar tudo que está acontecendo enquanto o servidor funciona.
</p>

</div>

</body>
</html>
