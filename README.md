# NovaPay — Hardening de Segurança na AWS Guiado por Spec, com Agentes de IA

**Papel:** Infrastructure & Operations Engineer · **Stack:** AWS · Claude Code · agentes de IA · skills do Claude
Code · AWS Systems Manager · CloudWatch · Linux · Git/GitHub

![Arquitetura da solução](imagens/ARQUITETURA-NOVAPAY.jpeg)

## O problema
Uma plataforma de pagamentos implantada na minha própria conta AWS, em um projeto prático baseado em um cenário real de
fintech: uma API serverless e um servidor EC2 legado que paga os lojistas todo fim de tarde. O head de segurança
respondeu a uma avaliação de infraestrutura anterior com um conjunto de regras de segurança de uma página: "Quem mudou
o quê, e quem aprovou? A partir de agora, as regras são estas." A plataforma quebrava cinco delas.

## O que eu fiz
- Transformei as regras de uma página na spec do projeto (`specs/security-rules.md`) e em regras de "sempre" e "nunca"
  nas instruções dos agentes (`CLAUDE.md`), para todo pedido ser conferido contra elas.
- Coloquei um agente `security-reviewer`, só leitura, para conferir a plataforma regra por regra e escrever a tabela
  do "antes" com prova.
- Dirigi o agente `infra-engineer` pelo hardening, uma mudança de cada vez: um plano com a prova e o caminho de volta de
  cada mudança, a minha aprovação, a mudança, a verificação, e uma linha no registro de mudanças.
- Transformei o procedimento inteiro numa skill reutilizável do Claude Code, a `/harden-server`, e provei rodando ela
  de novo.

## Resultados
| Regra | Antes | Depois |
|---|---|---|
| Servidores acessados só pelo SSM | SSH (22) aberto para a internet | Fechado; o SSM continua funcionando |
| Ninguém faz login como root | login de root permitido | Login de root desligado |
| Nada aberto para o mundo | Página de admin (8081) aberta para a internet | Fechada |
| Logs com retenção | Logs da API guardados para sempre | 30 dias |
| Alarme de erro nas funções voltadas ao cliente | Nenhum alarme na API | Alarme criado e testado |
| Toda mudança aprovada e registrada | Nenhum registro | `CHANGES.md`: cada mudança, a prova, quem aprovou |

- **5 brechas fechadas, 5 mudanças aprovadas, 0 interrupções:** os repasses do fim de tarde foram testados depois das
  mudanças e continuam rodando.
- **Uma skill reutilizável:** a segunda execução conferiu cada regra e respondeu "Nada mais para mudar."

## Evidências
| O que mostra | Print |
|---|---|
| A tabela do "antes", regra por regra | ![antes](imagens/CONFERENCIA-DE-SEGURANÇA-ANTES.jpg) |
| O plano e a minha aprovação | ![plano](imagens/PLANO.png) |
| O status de segurança verde | ![status](imagens/STATUS.jpg) |
| O alarme da API disparando no teste | ![alarme](imagens/ALARME.jpg) |
| A skill e a segunda execução | ![skill](imagens/SKILL.jpg) |
| O relatório de antes e depois | ![relatório](imagens/REPORT.jpg) |


## Como funciona
1. As regras ficam num arquivo de spec e nas instruções dos agentes.
2. Um agente só leitura confere, regra por regra, com prova.
3. O agente que corrige propõe uma mudança de cada vez; nada muda sem a minha aprovação.
4. Cada mudança é verificada e registrada; a skill repete o procedimento inteiro quando for preciso.


Construído na prática durante o AI Agents Bootcamp (The Cloud Bootcamp).