# LAB 001 - OWASP Juice Shop

## 1. Objetivo

Implantar e validar uma aplicação web vulnerável
em ambiente controlado utilizando Docker.

O laboratório será utilizado para estudar:
- Reconhecimento de aplicações web
- Análise de requisições HTTP
- Identificação de vulnerabilidades
- Segurança de aplicações
- Metodologias OWASP

## 2. Ambiente

| Componente | Configuração |
|---|---|
| Sistema operacional | Ubuntu via WSL2 |
| Container | Docker |
| Aplicação | OWASP Juice Shop |
| Imagem | bkimminich/juice-shop |
| Porta | 3000 |
| Acesso | http://localhost:3000 |

## 3. Implantação

A aplicação foi implantada utilizando Docker Compose.

Arquivo de configuração:
`compose.yaml`

## 4. Validação técnica

### 4.1 Teste HTTP

Comando:
`curl -I http://localhost:3000`

Resultado:
`HTTP/1.1 200 OK`

Status: APROVADO

### 4.2 Resposta da aplicação

Comando:
`curl -s http://localhost:3000 | head -c 500`

Resultado:
Documento HTML da aplicação OWASP Juice Shop.

Status: APROVADO

### 4.3 Docker Compose

Comando:
`docker compose -f labs/juice-shop/compose.yaml config`

Resultado:
Configuração interpretada sem erros.

Status: APROVADO

## 5. Análise inicial de HTTP

Cabeçalhos identificados:

- X-Content-Type-Options: nosniff
- X-Frame-Options: SAMEORIGIN
- Access-Control-Allow-Origin: *
- X-Recruiting: /#/jobs

Os cabeçalhos serão analisados posteriormente
durante os estudos de segurança HTTP.

## 6. Conclusão

A implantação da aplicação foi concluída com sucesso.

Os testes confirmaram:
- Disponibilidade HTTP da aplicação.
- Entrega do conteúdo HTML.
- Validade da configuração Docker Compose.

## 7. Próximas atividades

- Reconhecimento da aplicação.
- Enumeração de tecnologias e serviços.
- Interceptação de requisições HTTP.
- Análise de vulnerabilidades.
- Documentação das evidências.

---

Laboratório desenvolvido para fins educacionais
em ambiente local controlado.

## 8. Evidências

### Homepage do OWASP Juice Shop

![OWASP Juice Shop](evidencias/juice-shop-homepage.png)
