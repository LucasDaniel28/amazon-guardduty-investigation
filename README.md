# Investigação de Achados do Amazon GuardDuty

## Objetivo

Este repositório reúne um roteiro estruturado para analisar achados do Amazon GuardDuty, organizar hipóteses, identificar evidências técnicas e definir recomendações de contenção considerando o impacto operacional.

Material desenvolvido como atividade prática de estudos em segurança da informação e segurança em nuvem AWS.

## Arquivos

- [Prompt de investigação](PROMPT_INVESTIGACAO_GUARDDUTY.md): instruções completas, contexto do ambiente, formato de análise e limites.
- [Cenários de validação](PROMPT_INVESTIGACAO_GUARDDUTY.md#9-cenários-de-validação): três testes para verificar consistência, tratamento de informações ausentes e análise de alertas ambíguos.

## Cenário principal

O cenário-base considera um achado hipotético `UnauthorizedAccess:EC2/SSHBruteForce`, associado a uma instância EC2 pública que hospeda uma API de homologação.

Os dados são fictícios e servem exclusivamente para fins didáticos. Não representam uma conta AWS ou um incidente real.

## Como utilizar

1. Abra o arquivo [PROMPT_INVESTIGACAO_GUARDDUTY.md](PROMPT_INVESTIGACAO_GUARDDUTY.md).
2. Substitua os dados hipotéticos pelos detalhes disponíveis no console do GuardDuty, removendo informações sensíveis.
3. Realize a análise com as fontes de evidência autorizadas.
4. Confira cada hipótese diretamente nas fontes indicadas.
5. Não execute ações de contenção sem avaliar o impacto e obter aprovação do responsável pelo ambiente.

## Escopo e cuidados

- Um achado é um indicador que precisa ser investigado; não comprova, isoladamente, um comprometimento.
- Fatos, hipóteses e informações desconhecidas devem permanecer separados.
- Nenhum identificador, endereço IP, horário ou configuração deve ser presumido.
- O roteiro não executa alterações na infraestrutura.
- A preservação de evidências e a continuidade dos serviços devem ser consideradas durante toda a investigação.

## Tecnologias e conhecimentos relacionados

- Amazon GuardDuty
- Amazon EC2
- AWS CloudTrail
- VPC Flow Logs
- AWS Security Groups
- Amazon CloudWatch
- Linux e autenticação SSH

## Licença

Material disponibilizado para estudo e uso educacional.
