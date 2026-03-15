# 🏴 CTF Writeups — Bruno Neemias

> Documentação técnica de desafios CTF resolvidos — metodologia ofensiva com foco em análise de vulnerabilidades e recomendações defensivas.

---

## 👤 Sobre

Sou Bruno Neemias, estudante de segurança da informação com foco em **Blue Team** e defesa de sistemas. Este repositório documenta minha jornada em competições CTF — cada desafio resolvido é uma oportunidade de entender como atacantes pensam para construir defesas mais sólidas.

---

## 📁 Writeups

| # | Desafio | Categoria | Dificuldade | Técnicas |
|---|---------|-----------|:-----------:|----------|
| 01 | [República Unida de Valdoria](./valdoria/) | Web | ⭐⭐⭐ Intermediário | IDOR, JWT Forgery, AES Crypto, JS Reversing |

---

## 🧠 Metodologia

Em cada writeup sigo a estrutura:

1. **Reconhecimento** — mapeamento da superfície de ataque
2. **Enumeração** — descoberta de endpoints, arquivos e tecnologias
3. **Exploração** — identificação e execução do exploit
4. **Análise** — classificação das vulnerabilidades (CWE/CVSS)
5. **Recomendações** — como corrigir cada falha encontrada

> A etapa de recomendações é intencional — pensar em como defender é tão importante quanto saber atacar.

---

## 🛠️ Ferramentas Frequentes

![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?style=flat&logo=kali-linux&logoColor=white)
![Burp Suite](https://img.shields.io/badge/Burp_Suite-FF6633?style=flat&logo=burpsuite&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Bash](https://img.shields.io/badge/Bash-4EAA25?style=flat&logo=gnubash&logoColor=white)

`curl` • `gobuster` • `openssl` • `pyjwt` • `nmap` • `wireshark`

---

## 📊 Estatísticas

| Métrica | Total |
|---------|:-----:|
| CTFs resolvidos | 1 |
| Vulnerabilidades documentadas | 5 |
| Categorias exploradas | Web |

---

## 📚 Aprendizados por Categoria

### 🌐 Web
- JWT com secret fraco (CWE-1391)
- IDOR — Insecure Direct Object Reference (CWE-639)
- Bypass de autenticação via API direta
- Engenharia reversa de bundles JavaScript (SvelteKit)
- Criptoanálise AES-256-CBC com chave previsível

---

## 🔵 Visão Blue Team

Cada writeup inclui recomendações defensivas baseadas nas vulnerabilidades encontradas. Acredito que o profissional de segurança defensiva mais eficaz é aquele que compreende as técnicas ofensivas — não para utilizá-las indevidamente, mas para antecipar, detectar e neutralizar ameaças reais.

---

## 📬 Contato

- GitHub: [@brunoneemias](https://github.com/brunoneemias)

---

*Todos os desafios documentados aqui foram realizados em ambientes CTF autorizados, com fins exclusivamente educacionais.*
