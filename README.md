Simulação de Malwares em Python: Ransomware e Keylogger

> Aviso Legal (Disclaimer): Este projeto foi desenvolvido estritamente para fins educacionais, como parte de um desafio prático de cibersegurança da DIO (Digital Innovation One). Todos os testes foram realizados em um ambiente 100% controlado e isolado. O uso dessas técnicas fora de ambientes autorizados é ilegal e antiético.

---

Sobre o Projeto

O objetivo deste repositório é compreender, na prática, como ameaças digitais comuns operam internamente, como exploram brechas e, principalmente, como podemos detectar, mitigar e nos proteger contra esses ataques no mundo real.

O que foi implementado:

1. Ransomware Simulado:
   - Criação de arquivos de teste em ambiente seguro.
   - Script em Python utilizando criptografia simétrica (biblioteca cryptography) para criptografar os arquivos-alvo.
   - Geração de nota de resgate simulada.
   - Script de descriptografia utilizando a chave gerada para restaurar os arquivos originais.

2. Keylogger Simulado:
   - Captura de teclas pressionadas no teclado utilizando a biblioteca pynput.
   - Armazenamento local dos registros em um arquivo de texto (.txt).
   - Simulação de envio remoto/automático dos logs capturados por e-mail.

---

Tecnologias e Bibliotecas Utilizadas

- Linguagem: Python 3
- Bibliotecas:
  - cryptography (Fernet) — para criptografia e descriptografia de arquivos.
  - pynput — para monitoramento e captura de eventos do teclado.
  - smtplib / email — para simulação de exfiltração de dados via e-mail.

---

Como Executar (Ambiente Controlado)

1. Clone este repositório:
   ```bash
   git clone https://github.com
   ```
2. Instale as dependências necessárias:
   ```bash
   pip install cryptography pynput
   ```
3. Execute os scripts dentro de uma pasta isolada apenas com arquivos de teste.

---

Reflexão sobre Defesa e Prevenção

Entender o funcionamento ofensivo permite estruturar defesas mais eficazes:

- Antivírus e EDR: Soluções modernas monitoram comportamentos anômalos, como processos alterando muitos arquivos rapidamente (ransomware) ou interceptando entradas de teclado em segundo plano (keyloggers).
- Firewall e Monitoramento de Rede: Bloqueiam conexões de saída não autorizadas, impedindo que um keylogger envie logs via SMTP ou HTTP para servidores externos.
- Princípio do Menor Privilégio: Restringir permissões de administrador impede que scripts maliciosos alterem arquivos críticos do sistema ou se instalem na inicialização.
- Backups Offline (Regra 3-2-1): É a defesa definitiva contra ransomware, garantindo a recuperação dos dados sem ceder a extorsões.
- Conscientização do Usuário: A maioria dessas infecções começa via engenharia social (phishing, anexos suspeitos ou downloads piratas). Treinar usuários reduz drasticamente a superfície de ataque.

---

Aprendizados

Com este laboratório, foi possível visualizar a simplicidade estrutural por trás de ataques conhecidos e a importância de camadas múltiplas de segurança (defesa em profundidade) para proteger sistemas e dados.
