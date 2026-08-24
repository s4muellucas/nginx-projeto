# Nginx Projeto

Projeto desenvolvido para praticar a configuração e utilização do **Nginx** como servidor web, permitindo hospedar diferentes sites localmente em portas diferentes.

##  Tecnologias utilizadas

* Nginx 1.31.3
* HTML
* CSS
* Windows
* Git
* GitHub

## Estrutura do projeto

```text
nginx-projeto/
│
└── nginx-1.31.3/
    ├── conf/
    │   └── nginx.conf
    │
    └── html/
        └── sites/
            ├── tech/
            │   └── index.html
            │
            └── suporte/
                └── index.html
```

## ⚙️ Configuração do Nginx

O projeto utiliza dois servidores locais configurados no arquivo:

```text
nginx-1.31.3/conf/nginx.conf
```

### Site Tech

Executado na porta:

```text
http://localhost:8080
```

Configuração:

```nginx
server {
    listen 8080;
    server_name localhost;

    root C:/Users/CEPI/Desktop/samuellucas3b/nginx-1.31.3/html/sites/tech;

    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### Site Suporte

Executado na porta:

```text
http://localhost:8081
```

Configuração:

```nginx
server {
    listen 8081;
    server_name localhost;

    root C:/Users/CEPI/Desktop/samuellucas3b/nginx-1.31.3/html/sites/suporte;

    index index.html;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

## Como executar

Clone o repositório:

```bash
git clone https://github.com/s4muellucas/nginx-projeto.git
```

Entre na pasta:

```bash
cd nginx-projeto/nginx-1.31.3
```

Antes de iniciar, teste a configuração:

```bash
nginx.exe -t
```

Caso apareça:

```text
syntax is ok
test is successful
```

a configuração está correta.

Depois, inicie o servidor:

```bash
start nginx
```

Abra no navegador:

```text
http://localhost:8080
```

e:

```text
http://localhost:8081
```

##  Recarregar o Nginx

Depois de alterar o `nginx.conf`, teste novamente:

```bash
nginx.exe -t
```

Se estiver correto:

```bash
nginx.exe -s reload
```

## Parar o Nginx

Para encerrar o servidor:

```bash
nginx.exe -s stop
```

ou:

```bash
nginx.exe -s quit
```

##  Atenção

O arquivo `nginx.conf` atualmente utiliza caminhos absolutos como:

```text
C:/Users/CEPI/Desktop/samuellucas3b/nginx-1.31.3/html/sites/tech
```

Se o projeto for executado em outro computador ou em outra pasta, esses caminhos deverão ser alterados para corresponder ao local onde o projeto foi salvo.

##  Objetivo do projeto

Este projeto foi criado com objetivo educacional para aprender conceitos como:

* Configuração do Nginx
* Servidores web
* Hospedagem de páginas HTML
* Utilização de diferentes portas
* Arquivos de configuração
* Teste de configuração com `nginx -t`
* Inicialização e reinicialização de servidores

## Autor

**Samuel Lucas**

GitHub: [@s4muellucas](https://github.com/s4muellucas)

---

Projeto desenvolvido para estudos e prática com **Nginx**.
