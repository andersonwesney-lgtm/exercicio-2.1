# Exercício 2.1 — Mapa de atores

**Aluno:** Anderson Wesney de Almeida Souza  
**Disciplina:** Transformação Digital no Governo — IDP-TD 2026  
**Serviço:** atendimento ao Seguro-Desemprego do trabalhador formal pelo canal telefônico CAIXA Cidadão/URA, da Caixa Econômica Federal.  
**Data de elaboração:** 5 de dezembro de 2026.

## Índice dos oito entregáveis

1. [Meta-prompt](A_meta_prompt.md)
2. [Pesquisa inicial — v1](B_relatorio_assistente_v1.md)
3. [Primeira auditoria](B_relatorio_auditoria_v1.md)
4. [Pesquisa revisada — v2](B_relatorio_assistente_v2.md)
5. [Segunda auditoria](B_relatorio_auditoria_v2.md)
6. [Pesquisa final — v3](B_relatorio_assistente_v3.md)
7. [Sessão grill-me](C_grill_transcript.md)
8. [Mapa de atores](C_mapa_atores.md)

## Método e andamento

Pesquisa e revisões: **OpenAI/Codex**, com pesquisa web em fontes oficiais e consulta à aula 2. Auditorias: **Google/Gemini**, executadas pela CLI Gemini; o modelo que produziu ambas as respostas foi `gemini-3-flash-preview`, conforme as estatísticas das execuções. O modelo inicialmente selecionado pela CLI apresentou erro e não produziu os relatórios. São duas famílias distintas.

As duas respostas do Gemini foram preservadas integralmente. A auditoria foi feita sobre o corpus fornecido, sem navegação independente, porque a ferramenta de pesquisa web do Gemini apresentou limite de cota. Na segunda execução, os dados de identificação do aluno foram removidos do material enviado. A tentativa anterior com Claude Code falhou antes de produzir conteúdo e não é contada como auditoria.

Os oito arquivos estão preparados. A sessão da parte C foi conduzida no Codex seguindo a skill `grill-me`/`grilling`, de [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/skills/productivity), instalada localmente, com uma pergunta por vez. O transcript contém as interações reais e o mapa reúne 16 atores, oito no núcleo e oito no apoio. A entrevista acadêmica não constitui pesquisa com beneficiários nem validação da operação interna da CAIXA.

**Ressalva da entrevista:** na rodada 8, o aluno pediu duas vezes que o assistente respondesse. A escolha foi registrada como recomendação do assistente R8, separada das decisões D1–D7. Isso não equivale à adoção pessoal exigida no passo C.4 do tutorial. Na rodada 3, a resposta literal “execute” foi interpretada como aplicação da recomendação, com a interpretação explicitada. Nenhuma fala foi fabricada para atribuir uma escolha ao aluno.

## Validação

Verificação local em 05/12/2026: **30 verificações passaram e uma ficou pendente**. Foram confirmados os oito arquivos, tamanhos mínimos, versões distintas, conteúdo integral dentro do limite do coletor, marcador, índice e os 16 atores nomeados no transcript. A pendência é a decisão pessoal da rodada 8. A existência de oito marcadores de rodada é uma checagem estrutural; não elimina essa ressalva pedagógica.

Validação oficial e submissão executadas em 05/12/2026 com `autograde validar 2.1 --auto-submit`. A CLI confirmou a gravação da submissão. O boletim e o comprovante detalhados foram preservados localmente; a ressalva sobre respostas curtas ou delegadas na entrevista permanece explícita.

O marcador [`.autograde-exercise`](.autograde-exercise) identifica o exercício `2.1`. Com a CLI instalada e autenticada, executar na raiz deste repositório:

```powershell
autograde validar 2.1
```

[Roteiro do professor](https://github.com/alexlopespereira/idp_governodigital/blob/main/exercicios/tutorial_2.1.md).

## Revisão do mapa em 19/12/2026

A [entrevista](C_grill_transcript.md) foi complementada com o bloco completo de sete perguntas e respostas da [sessão de 10/12 sobre o mesmo serviço](https://github.com/andersonwesney-lgtm/exercicio-3.1/blob/1dfcd2cba1098e6dee54d1440e6860e14b1d6d2f/C_grill_transcript.md). O [mapa](C_mapa_atores.md) explica como essas escolhas afetam o acesso, o atendimento humano condicional, os limites da informação técnica e a avaliação da orientação. Os registros e as ressalvas de 05/12 permanecem como histórico. A recomendação R8 continua com a autoria do assistente.

## Conferência da primeira auditoria em 19/12/2026

O Gemini revisou os achados sobre recontatos, incentivos, vozes críticas e vínculos dos atendentes. A [nota complementar](B_relatorio_auditoria_v1.md) separa os excertos literais dessa revisão das observações do Codex e da resposta integral de 05/12. As hipóteses continuam sujeitas à verificação com usuários e gestores.
