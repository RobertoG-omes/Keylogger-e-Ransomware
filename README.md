# criptografar-e-descriptografar

# Simulação Educacional de Malware em Python (Ransomware & Keylogger)

Projeto prático desenvolvido para fins educacionais e de defesa cibernética, simulando em ambiente controlado o comportamento básico de um ransomware e de um keylogger em Python, acompanhado de análise defensiva.

> **Aviso Legal e Ético:** Todo o código deste repositório foi criado exclusivamente para estudo, laboratório isolado e documentação de defesa. Não execute estes scripts em máquinas de produção, redes corporativas ou sistemas de terceiros.

## Estrutura do Repositório

- `test_files/` — Diretório isolado com arquivos fictícios para testar criptografia e recuperação.
- `ransomware.py` — Script simulado de criptografia sobre os arquivos de teste e geração de nota/mensagem de resgate.
- `descriptografar.py` — Script de recuperação para reverter a criptografia dos arquivos de teste.
- `chave.key` — Arquivo de chave previsto para o laboratório (atualmente vazio no repositório; recomendado manter fora do versionamento em projetos reais).
- `keylogger.pyw` — Variante de captura de teclas voltada a execução sem janela de console em ambiente de teste.
- `keylogger_email.py` — Simulação de registro de teclas com envio periódico/automático por e-mail em conta de testes.
- `README.md` — Documentação técnica e reflexões de defesa.

## Pré-requisitos e Ambiente Seguro

- Python 3.x em máquina virtual isolada (ex.: snapshot limpo, sem pastas sincronizadas em nuvem e sem acesso a dados sensíveis).
- Credenciais de teste via variáveis de ambiente (nunca *hardcoded* no código) caso teste o envio de e-mail.

## Como Executar (Apenas em Laboratório)

1. Confirme que os alvos estão restritos a `test_files/`.
2. Execute o fluxo de criptografia e recuperação:
   ```bash
   python ransomware.py
   python descriptografar.py
