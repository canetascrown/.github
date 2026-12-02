# Política de segurança

## Encontrou uma falha de segurança?

**Não abra uma issue nem um PR público descrevendo a falha.**

Fale direto com o time de TI pelos canais internos da empresa e marque o time `@canetascrown/seguranca`.

Inclua, se puder:

- Em qual repositório ou sistema está o problema
- Como reproduzir
- Qual o impacto (ex.: vazamento de dado, acesso indevido, credencial exposta)

## Vazou uma senha, token ou chave?

1. **Troque a credencial na origem** (Sankhya, HubSpot, banco, provedor de nuvem etc.) o quanto antes. Apagar do código não resolve: o histórico do Git guarda tudo.
2. Atualize o valor nos *Secrets* do GitHub e em qualquer lugar que use essa credencial.
3. Avise o time de TI.

## Boas práticas

- Senhas e tokens ficam em **Settings → Secrets and variables**, nunca no código.
- Arquivos `.env`, chaves (`.pem`, `.key`, `.p12`, `.jks`) e backups de banco são bloqueados no push. Se o push for recusado por isso, não tente contornar: fale com o time de TI.
