# 🧪 Cybersecurity Labs

Laboratórios práticos de Python e cibersegurança, feitos para aprender na prática e documentar cada passo.

![Status](https://img.shields.io/badge/status-em_constru%C3%A7%C3%A3o-orange?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)

## 📁 Estrutura

```
cybersecurity-labs/
├── labs/
│   └── juice-shop/       # laboratório com o OWASP Juice Shop
├── documentacao/
│   └── inventario/       # inventário do ambiente de estudos
├── main.py               # primeiro script em Python
└── README.md
```

## 🔬 Laboratórios

| Lab | O que é | Status |
|---|---|---|
| [OWASP Juice Shop](labs/juice-shop) | Prática de segurança web em uma aplicação propositalmente vulnerável. *(descrever o que foi testado e as ferramentas usadas)* | Em andamento |
| [Inventário](documentacao/inventario) | Registro do ambiente de estudos. *(descrever o que está inventariado)* | Em andamento |
| [Script em Python](main.py) | Consulta o IP público usando a biblioteca `requests` | Concluído |

## 🐍 Como executar o script

```bash
pip install requests
python main.py
```

O script faz uma requisição HTTP e mostra o status e as informações de IP retornadas.

## ⚠️ Aviso

Todos os testes são feitos apenas em ambiente próprio, criado para estudo. Não use estas técnicas contra sistemas sem autorização.

## 🚧 Próximos passos

- [ ] Documentar os achados do Juice Shop, com prints e a explicação de cada vulnerabilidade
- [ ] Criar novos scripts em Python voltados para segurança
- [ ] Adicionar um README em cada pasta de laboratório

⬅️ [Voltar aos projetos](https://github.com/Vlissxn/Projetos)
